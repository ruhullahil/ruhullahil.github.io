---
title: "Direct to MyInvois: connecting a Malaysian kids' store to e-invoicing from Odoo Community"
description: "Malaysia made e-invoicing mandatory, and a kids' retail store on Odoo Community had to comply. They wanted a direct connection to the tax authority, not an intermediary. Here is how I built it from Bangladesh, with a queue, batches and fingerprints."
tags: [Odoo, E-Invoicing, Malaysia, Case Study, API]
---

In January 2025 a kids' retail store in Malaysia got in touch with me. They had one question: *can you connect our Odoo to MyInvois?*

They were not asking because it sounded nice. Malaysia was making e-invoicing mandatory, the deadline was coming, and their Odoo could not do it. This post is about how we got there: the rules, the choices, the parts that were harder than they looked, and what I would tell anyone starting the same job.

## What changed in Malaysia

Malaysia's tax authority, LHDN (the Inland Revenue Board), runs a system called **MyInvois**. Since the rollout, a business does not just print an invoice and hand it over. Every invoice has to be sent to MyInvois first. MyInvois checks it, and if everything is right, it gives the invoice a unique ID and marks it **valid**. Only then is it a proper invoice.

The rollout came in phases by annual turnover: the largest businesses from August 2024, and more and more businesses through 2025. For a retailer, that means every sale has to end up in MyInvois in some form.

It also works the other way. Invoices that **suppliers** issue to the store are in MyInvois too, so the store can pull them from there and turn them into bills instead of typing them in.

## The store, and the problem

The store sells clothes, toys and other things for children. Most customers are parents paying at the counter. The store already ran its sales and stock on **Odoo Community**.

That was the problem. At that time, Odoo Community had no MyInvois support at all. The government was pushing, the company had to comply, and the software they used every day had nothing for it.

## Two ways to connect

There were two options.

**1. Go through an intermediary.** Some providers, Odoo among them, connect to MyInvois for you. You send them your invoices and they deal with the government system. This is the easy path. You do not touch the API, the format or the certificates.

**2. Connect directly.** Your own system talks to the MyInvois API: it logs in, builds the documents, sends them and reads the results.

The store chose **direct**. They wanted no middleman between their invoices and the tax authority, and no extra party in the chain. It is a fair choice. It also meant all the hard parts were now our job.

## Why direct was hard

**The format.** MyInvois does not accept "an invoice". It accepts a **UBL 2.1** document, in XML or JSON, with fields that do not exist in a normal Odoo sale. The format also did not stand still. It started as document version 1.0 and later moved to version 1.1, which requires a **digital signature** on every document. So we built for one version and then had to upgrade while the store was already using it.

The JSON version of UBL is not the JSON you might expect. Every value is wrapped in a list of objects, so a single invoice number looks like this:

```json
{
  "_D": "urn:oasis:names:specification:ubl:schema:xsd:Invoice-2",
  "_A": "urn:oasis:names:specification:ubl:schema:xsd:CommonAggregateComponents-2",
  "_B": "urn:oasis:names:specification:ubl:schema:xsd:CommonBasicComponents-2",
  "Invoice": [{
    "ID": [{ "_": "POS/2025/00142" }],
    "IssueDate": [{ "_": "2025-02-03" }],
    "InvoiceTypeCode": [{ "_": "01", "listVersionID": "1.1" }],
    "DocumentCurrencyCode": [{ "_": "MYR" }]
  }]
}
```

A real invoice is a few hundred lines of this. One misplaced bracket, and MyInvois rejects it.

**The data Odoo did not have.** Each document needs things like:

- the seller's **TIN** (tax ID), business registration number and SST number,
- an **MSIC code**, the government's code for the type of business,
- the buyer's TIN and ID type (business registration, national ID, passport),
- a **classification code** on every line,
- tax type codes, unit codes, state and country codes.

None of these were in the store's Odoo. So part of the work was not code at all: adding the fields, then sitting down with the store to fill them in for the company, the customers and the products.

**Distance.** I was in Bangladesh. Some parts of the MyInvois portal were not available to me from here, and the e-invoice server did not work from here at all. I could not just open the portal and click around to see what happened to a document. That changed how I built everything. The system had to keep a complete record of every request and every answer, because often that record was the only view I had.

**Limits.** MyInvois limits how many requests you can make per minute. A busy day at a store means a lot of sales. If every sale sends its own request the moment it is confirmed, you burn through the limit and start getting errors exactly when the store is busiest.

## The design

This is the flow we ended up with.

![How a sale gets from Odoo to MyInvois and back](/assets/img/myinvois-flow.svg)

### 1. Do not send right away. Queue it.

When a sale is confirmed, Odoo does not call MyInvois. It builds the document and puts it in a **queue** with the state *pending*. The cashier is never waiting for a government server. If MyInvois is slow, or down, the sale still goes through, and the document waits.

### 2. Send in batches

MyInvois accepts many documents in one submission: up to **100 documents**, as long as the whole request stays under **5 MB** and no single document is over 300 KB. So a scheduled job wakes up, takes the pending documents, packs them into batches that fit those limits, and sends each batch as one request.

Instead of 100 requests for 100 sales, that is **one request**. That one decision is what kept us inside the request limit.

```python
MAX_DOCS = 100
MAX_BYTES = 5 * 1024 * 1024 - 50_000  # stay safely under 5 MB

def make_batches(docs):
    """Group queued documents into submissions MyInvois accepts."""
    batch, size = [], 0
    for doc in docs:
        doc_size = len(doc.payload_b64)
        if batch and (len(batch) == MAX_DOCS or size + doc_size > MAX_BYTES):
            yield batch
            batch, size = [], 0
        batch.append(doc)
        size += doc_size
    if batch:
        yield batch
```

If the API still answers *too many requests*, the job stops and tries again later. The documents just stay in the queue. Nothing is lost.

### 3. Fingerprint every document

With queues and retries comes a new risk: **sending the same invoice twice**. A job can time out after MyInvois received the batch but before we saved the answer. Run it again naively, and the same sale is submitted a second time.

So every document gets a **fingerprint**: a SHA-256 hash of the exact document. MyInvois asks for that hash anyway with each document. We also use it ourselves:

- Before a document goes into the queue, we check whether that fingerprint is already queued, submitted or valid. If it is, we skip it.
- After a timeout, we first ask MyInvois what happened to the earlier submission before we send anything again.

```python
import base64, hashlib

def fingerprint(document_bytes):
    """SHA-256 of the exact document. Same bytes, same fingerprint."""
    return hashlib.sha256(document_bytes).hexdigest()

def to_submission_item(doc):
    raw = doc.document_bytes
    return {
        "format": "JSON",
        "documentHash": fingerprint(raw),
        "codeNumber": doc.name,
        "document": base64.b64encode(raw).decode(),
    }
```

### 4. Store exactly what was sent

This was the part I was most careful about. For every invoice we save:

- the **exact document** that was sent, byte for byte, not a version rebuilt later,
- its fingerprint,
- the submission ID, the document **UUID** and the **long ID** MyInvois returns,
- the status, and the full error message if it was rejected,
- when it was sent and when it was validated.

Why so strict? Because the valid e-invoice is the document MyInvois accepted. If someone edits a product name in Odoo next month and the system rebuilds the document from today's data, it is no longer the document the tax authority has. When the auditor asks "what did you send for this sale?", the answer has to be the real thing.

It also saved me again and again during development. From Bangladesh, the stored request and the stored answer were how I understood every rejection.

### 5. Read the result, and close the loop

A submission is checked asynchronously, so after sending a batch the job comes back and asks for its status. Each document comes back **valid** or **invalid**.

- **Valid:** we save the UUID and long ID and put a **QR code** on the receipt. The QR code links to the invoice on MyInvois, so the customer can check it is real.
- **Invalid:** the invoice is marked in Odoo with the error message from MyInvois, in plain sight. Someone fixes the data, a missing TIN for example, and puts it back in the queue.

### 6. The other direction: bills

The same connection is used to **pull** documents that suppliers issued to the store. Those can become vendor bills in Odoo, so the purchase side gets the same benefit: the data comes from the validated invoice, not from someone typing it off a PDF.

## What the store got

| | Before | After |
|---|---|---|
| E-invoicing | Not possible in their Odoo | Every invoice goes to MyInvois from Odoo |
| Middleman | Would have needed one | **Direct** connection, no third party |
| Busy hours | One request per sale would hit the limits | Sales queued, sent in batches |
| Duplicates | Retries could send an invoice twice | Fingerprint check before every send |
| Audit trail | None | Exact sent document, hash, UUID and status per invoice |
| Rejections | Would be invisible | Shown on the invoice with the reason, re-sent after a fix |
| Supplier invoices | Typed in by hand | Pulled from MyInvois into bills |

Most of all, they could keep using the Odoo they knew and still comply, without paying a middleman for every invoice.

## What I learned

- **Never let the cashier wait for a government server.** Queue first, send later.
- **Batch whenever the API allows it.** It is the cheapest way to live with rate limits.
- **Retries need fingerprints.** Anything that can be sent twice will be, sooner or later.
- **Store what you sent, not what you could rebuild.** For tax documents, "close enough" is not the same document.
- **Log as if you cannot see the screen.** For me that was literally true, and it made the system easier to support for everyone else too.

If you run Odoo in Malaysia and need the same thing, or you are building a direct integration yourself and have hit a wall, you can reach me through this site.

— Toru
