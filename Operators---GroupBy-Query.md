According to Gian, this is the most complex query.

## Approach

## Implementation Notes

* `Grouper` appears to be a variation on a hash agg implementation.
  * `SpillingGrouper`
* `GroupByRowProcessor`:
  * Does "higher-level" groupings. Appears to be the first stage of a two-stage agg
  * Applies filters
  * Can write temporary results to a storage location
  * Uses a `Grouper` internally
  * Uses `Sequence.accumulate()` to do the aggregation.
  * Accumulates virtual columns

### `BufferHashGrouper`
  * An arena of size entrySize * entryCapacity
  * Each entry is a bucket
  * Bucket layout: [hash|key|payload], where hash is an int, key is fixed width and payload is fixed width
    * Fixed-width payloads make sense for aggregations.
    * Fixed-width keys? Does this assume we use dictionary indexes instead of strings?
  * High-order bit of the hash is the in-use flag: 0 = empty, 1 = full
    * So hash values are 31 bits and thus positive

Case study of a typical grouper

* Is given a buffer which is split into a has table buffer and an offset list buffer
* Hash table is implemented via `ByteBufferHashTable`.
  * Implements a resizable hash table within a buffer.
  * Plan to reuse this as-is.