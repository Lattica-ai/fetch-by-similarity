# Lattica Fetch-by-Similarity Submission

This document describes Lattica's submission to the Fetch-by-Similarity FHE benchmarking workload.

In this doc we provide a description of the workload structure, cryptographic parameterization, level and scale management, and performance characteristics of the submission. Unless stated otherwise, the data reported here corresponds to an end-to-end execution of the harness.

---

## Database Configuration

| | **Small** | **Medium** |
| --- | --- | --- |
| **Database size** | 50,000 records | 1,000,000 records |
| **Record dimension** | 128 | 256 |
| **Payload dimension** | 7 | 7 |

The submission evaluates encrypted similarity queries against a fixed encrypted database and returns matching payloads. Both sizes run the same pipeline with the same cryptographic parameters; they differ in the database and in how the query is expanded (see below).

---

## Execution environment

**Client**

* AWS EC2 c8a.8xlarge
* AMD EPYC 9R45: 32 vCPUs, 64 GB RAM

**Server**

* NVIDIA RTX PRO 6000 Blackwell Workstation Edition (96 GB)

The client reaches the server over the public internet, so the communication steps and the end-to-end times below include that network.

---

## Cryptographic parameters and security

The submission uses the following parameters:

* **Ring dimension:** 2**15 = 32768
* **Total modulus size:** ~725 bits (420 compute levels + 305 GHS)
* **Secret key distribution:** sparse ternary, Hamming weight 1024

With this secret key distribution, the ring dimension supports a modulus of up to ~836 bits at the 128-bit security target. The ~725-bit modulus used here is below that bound: its lowest attack estimate is approximately 148 bits.

---

## Pipeline levels breakdown

### 2D moduli chain

We are using a technique that we call a *2D moduli chain*, which allows us to decouple optimizations related to plaintext scaling via mod-switching, and optimizations related to the machine register size.

Each ROW of our 2D chain is a single int64 number, which is the product of one or more “good” primes. Conceptually, each element in the 2D chain can be consumed as a level (in the context of mod-switching), so the overall number of levels is the sum of number of COLs in each ROW. However, the size and computational overhead grows with the number of ROWS rather than with the number of levels.

### Pipeline steps
The client sends a single encrypted query. Every step below runs on the backend, under encryption.

1. **Query rotations**
   * The backend computes the rotated copies of the query that the inner product needs. They consume no level.
   * Small: 16 copies (the unrotated one included), for a db held in 4 groups of 16 complex-packed features. Medium: all 128 copies, in two stages (8 copies first, then 16 rotations of that set of 8), for a db held in a single group of 128.
2. **Inner product**
   * Each db group is multiplied by the query copies and the products are summed. On small, the 4 group sums are then rotated into place and added.
   * Adding the result to its complex conjugate gives every record's similarity score.
3. **Cheb threshold**
   * A Chebyshev polynomial of degree 15 turns each score into a selector: a fixed value for a match, and zero for a non-match.
   * The polynomial is fitted to zero for scores below 0.45 (small) or 0.35 (medium), and to the fixed value for scores above 0.9. Between those two it is a free transition: this margin sits in the gap the workload's data leaves between non-matching and matching scores, around the 0.8 threshold.
4. **Running sum**
   * The slots form 1024 columns. A column runs through all the db's ciphertexts, so it holds about 49 records on small and 977 on medium.
   * A running sum of the selectors along each column gives every match its position among the matches of its column.
5. **Mul selectors X running sum**
   * Multiplying the running sum by the selectors keeps that position at the matching records and clears all other slots.
6. **Indicator masks**
   * A polynomial indicator turns the position into 4 one-hot masks: mask j is 1 at the record that is the j-th match of its column, and 0 elsewhere.
   * A column can therefore return up to 4 matches.
7. **Extract and pack payloads**
   * Each mask is multiplied by the payloads, and summing along the columns leaves the payload of every column's j-th match.
   * A packing mask then places these payloads in the 2 result ciphertexts, which the client decrypts.

Both pipelines return a compressed subset of the payload dataset: only the payloads of the matching records, packed into 2 ciphertexts (1.0 MB) whatever the size of the database. The client therefore never receives the rest of the dataset.

### Moduli chain structure
```python
full_q_list_precision=(
                    (60, 30),  # inner product, chebyshev threshold
                    (60, 30),  # chebyshev threshold
                    (60, 30),  # chebyshev threshold, running sum
                    (60, 30),  # running_sum * selectors, indicator
                    (60, 30),  # indicator
                    (60, 30),  # indicator, one_hots * payloads
                    (60,),     # payloads * packing mask
                ),
stage_sizes_running_sum = [4, 4]           # the sum runs over a column's 16 slots (2**14 slots / 1024 columns)
stage_sizes_sum_slots   = [4, 4]           # the column sums run over the same 16 slots, and consume no level
ghs_keyswtich_scale     = 5*(61,)          # scale-up by additional 305 bits

input_pt_scale    = 2**30
```

### Scale management and level consumption
The pipeline carefully controls scale growth and modulus switching to maintain precision throughout the computation. Key properties include:

* Deferred modulus switching after multiple constant multiplications: the running sum's two stages share one 30-bit prime, with their masks encoded at a scale of 2**15.
* No modulus switch after the last multiplication: the payloads' scale and the packing mask's scale fit together in the last prime.


## Performance characteristics

| | **Small** | **Medium** |
| --- | --- | --- |
| **Evaluation key** | 156 MB | 180 MB |
| **Encrypted database** | 473 MB | 13.8 GB |
| **Encrypted query** | 1.8 MB | 1.8 MB |
| **Encrypted result** | 1.0 MB | 1.0 MB |
| **Total inference time** (**includes network time**) | 1.7 s | 1.8 s |
| **Compute inference time** (**compute time only**) | 6.1 ms | 71.4 ms |


### Homomorphic computation time breakdown (small)

* Query rotations: 0.6 ms
* Inner product: 1.4 ms
* Cheb threshold: 1.5 ms
* Running sum: 0.6 ms
* Mul selectors X running sum: 0.2 ms
* Indicator masks: 1.0 ms
* Extract and pack payloads: 0.8 ms

## Comparative reference

Relative to the reference OpenFHE implementation provided with the benchmark suite, as measured in the suite's upstream repository (`measurements/small`, `measurements/medium`):

**Small**

| **Stage** | **Lattica**                    | **OpenFHE** |
| --- |--------------------------------|-------------|
| **Key Generation** | 1.3 s                          | 3.9 s       |
| **DB encryption** | 2.0 s                          | 32.8 s      |
| **Encrypted computation** | 0.0061 s (1.7 s end-to-end) | 76.2 s      |
| **Public & evaluation keys** | 0.15 G                         | 2.4 G       |
| **Encrypted database** | 0.46 G                         | 5.6G        |
| **Encrypted query** | 1.8 M                          | 24M         |


* Encrypted computation is approximately **12,000x faster**.
* Ciphertext sizes (query, keys, database) are **13x, 16x, 12x smaller**, respectively.

**Medium**

| **Stage** | **Lattica**                    | **OpenFHE** |
| --- |--------------------------------|-------------|
| **Key Generation** | 1.4 s                          | 4.0 s       |
| **DB encryption** | 39.6 s                         | 1442.5 s    |
| **Encrypted computation** | 0.071 s (1.8 s end-to-end) | 1240.5 s    |
| **Public & evaluation keys** | 0.18 G                         | 2.8 G       |
| **Encrypted database** | 13.8 G                         | 171.5G      |
| **Encrypted query** | 1.8 M                          | 24M         |


* Encrypted computation is approximately **17,000x faster**.
* Ciphertext sizes (query, keys, database) are **13x, 16x, 12x smaller**, respectively.

All comparisons are performed at comparable security levels.

