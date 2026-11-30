---
title: "Slides 23: Consistency and Integrity"
description: "Consistency and Integrity"
author: Peter Bui
keywords: lecture,osp,file systems,consistency,integrity"
url: https://pnutz.h4x0r.space/courses/cse.30341.fa26/slides23.html
theme: domer-slides
---

<!-- _class: lead -->

# CSE 30341

## Consistency and Integrity

---

# Questions

<div class="font-large">

1. What is the problem of <strong class="danger">crash consistency</strong> and how do
   <strong class="primary">file systems</strong> deal with it?

2. What is the problem of <strong class="danger">data integrity</strong> and how do
   <strong class="primary">file systems</strong> deal with it?

</div>

---

# Crash Consistency: <span class="gold">Problem</span>

Data written to the <strong class="primary">file system</strong> must <strong
class="success">persist</strong>, that is be accessible in the future.
Unfortunately, some events can lead to <strong
class="danger">inconsistent</strong> on-disk structures:

<img
src="https://upload.wikimedia.org/wikipedia/commons/3/3b/Windows_9X_BSOD.png"
class="float-right">

- <strong class="danger">Power loss</strong>
- <strong class="danger">System crash</strong>
- <strong class="danger">Forced removal</strong>

---

# Crash Consistency: <span class="gold">Lack of Atomicity</span>

<div class="centered margin-top-0-5">

<img src="static/img/slides23-consistency-atomicity.svg">

</div>

Suppose we want to **append to existing file**.  We will need the following:

1. <strong class="danger">Allocate new data block (update data bitmap)</strong>.
2. <strong class="warning">Write data to new data block</strong>.
3. <strong class="caution">Record pointer to data block (update inode table)</strong>.

<div class="alert danger-bg centered">

`1` **logical operation** actually requires `3` **write operations**.

</div>

---

# Crash Consistency: <span class="gold">Scenarios</span>

<br>

<div class="alert special-bg centered">

What happens if **only certain data** is written?

</div>

<table class="bordered">
<thead>
    <th class="danger-bg">Data Bitmap</th>
    <th class="warning-bg">Data Block</th>
    <th class="caution-bg">Inode Table</th>
    <th class="info-bg">Outcome</th>
</thead>
<tbody>
<tr class="centered">
    <td class="danger-bg"><b>X</b></td>
    <td class="warning-bg"></td>
    <td class="caution-bg"></td>
    <td class="info-bg"><strong class="danger">Inconsistent</strong>, <strong class="caution">Space Leak</strong></td>
</tr>
<tr class="centered">
    <td class="danger-bg"><b></b></td>
    <td class="warning-bg"><b>X</b></td>
    <td class="caution-bg"><b></b></td>
    <td class="info-bg"><strong class="success">Consistent</strong>, <strong class="danger">Data Loss</strong></td>
</tr>
<tr class="centered">
    <td class="danger-bg"><b></b></td>
    <td class="warning-bg"><b></b></td>
    <td class="caution-bg"><b>X</b></td>
    <td class="info-bg"><strong class="danger">Inconsistent</strong>, <strong class="warning">Garbage</strong></td>
</tr>
<tr class="centered">
    <td class="danger-bg"><b>X</b></td>
    <td class="warning-bg"><b>X</b></td>
    <td class="caution-bg"></td>
    <td class="info-bg"><strong class="danger">Inconsistent</strong>, <strong class="caution">Space Leak</strong></td>
</tr>
<tr class="centered">
    <td class="danger-bg"><b>X</b></td>
    <td class="warning-bg"><b></b></td>
    <td class="caution-bg"><b>X</b></td>
    <td class="info-bg"><strong class="success">Consistent</strong>, <strong class="warning">Garbage</strong></td>
</tr>
<tr class="centered">
    <td class="danger-bg"><b></b></td>
    <td class="warning-bg"><b>X</b></td>
    <td class="caution-bg"><b>X</b></td>
    <td class="info-bg"><strong class="danger">Inconsistent</strong></td>
</tr>
</tbody>
</table>

---

# Crash Consistency: <span class="gold">FSCK</span>

<div class="columns-1-3">

<div class="centered">

To recover from such scenarios, we can use the <strong class="special">file
system checker</strong> to repair the <strong class="primary">file
system</strong> (*usually runs at startup or before a device is mounted*).

</div>

<div>

1. <strong class="info">Superblock</strong>: Perform sanity checks.

2. <strong class="success">Free Blocks</strong>: Scan inodes and pointers to determine which
   blocks are in-use.

3. <strong class="caution">Inode State</strong>: Check inode is structurally sound (*otherwise
   clear it*).

4. <strong class="caution">Inode Links</strong>: Check reference counts of links (*dangling
   inodes more to lost+found*).

5. <strong class="warning">Duplicates</strong>: Check if multiple inodes point to same block
   (*copy if necessary*).

6. <strong class="danger">Bad Blocks</strong>: Check for any bad pointers (*clear if bad*).

7. <strong class="hljs-comment">Directory Checks</strong>: Checks structure and links.

</div>

</div>

---

# Crash Consistency: <span class="gold">Data Journaling</span>

To speed up <strong class="special">file system checking</strong>, we can use a
<strong class="caution">write-ahead log</strong> to record our intentions and then perform
those changes:

<br>

<div class="centered">

<img src="static/img/slides23-consistency-data-journaling.svg">

</div>

1. <strong class="success">Journal Write</strong>: Write contents of transaction to log.

2. <strong class="caution">Journal Commit</strong>: Write transaction commit block to log.

3. <strong class="danger">Checkpoint</strong>: Write the contents of update to disk.

---

# Crash Consistency: <span class="gold">Journaling Recovery</span>

With this <strong class="caution">journal</strong>, we can recover from a <strong class="danger">system
crash</strong> by scanning for any committed transactions and
<strong class="success">redo</strong> them in order:

<table class="bordered">
<thead>
    <th class="special-bg">Crash Before...</th>
    <th class="special-bg">Action</th>
</thead>
<tbody>
<tr class="success-bg">
    <td><b>Journal Write</b> completed</td>
    <td>Skip this transaction, <strong class="danger">data loss</strong>.</td>
</tr>
<tr class="caution-bg">
    <td><b>Journal Commit</b> completed</td>
    <td>Skip this transaction, <strong class="danger">data loss</strong>.</td>
</tr>
<tr class="danger-bg">
    <td><b>Checkpoint</b> completed</td>
    <td>Replay transaction, duplicating work.</td>
</tr>
</tbody>
</table>

<br>

<div class="alert warning-bg centered">

Note, the purpose of this is to make sure the <strong class="primary">file system data
structures</strong> are **consistent**, not necessarily to guarantee we have
our data...

</div>

---

# Crash Consistency: <span class="gold">Metadata Journaling</span>

Unfortunately, <strong class="caution">data journaling</strong> is slow since we have to
perform <strong class="danger">double the amount of writes</strong>.  Instead, we can only
<strong class="warning">journal the metadata</strong>:

<br>

<div class="centered">

<img src="static/img/slides23-consistency-metadata-journaling.svg">

</div>

1. <strong class="warning">Data Write</strong>: Write data to final location.
2. <strong class="success">Journal metadata write</strong>: Write begin transaction block.
3. <strong class="caution">Journal commit</strong>: Write transaction commit block.
4. <strong class="danger">Checkpoint metadata</strong>: Write metadata to final location.
5. <strong class="info">Free</strong>: Mark transaction free.

---

# Crash Consistency: <span class="gold">Revoke Records</span>

For either approach, we have to deal with the problem of <strong class="danger">block
reuse</strong>:

```bash
touch   top.secret # Allocate Inode 10
cat   > top.secret # Add data to data block 10
rm -f   top.secret # Release Inode 10 and data block 10
touch   cool.beans # Allocate Inode 10
cat   > cool.beans # Add data to data block 10
```

- Replaying these transactions would cause the contents of top.secret to
  <strong class="danger">overwrite</strong> cool.beans!

- To prevent this, we can insert <strong class="caution">revoke
  records</strong> to the log to mark transactions to be skipped during <strong
  class="success">replay</strong>.

---

# Data Integrity: <span class="gold">Problem</span>

While <strong class="special">fsck</strong> and <strong
class="caution">journaling</strong> help keep the <strong class="primary">file
system</strong> <strong class="danger">consistent</strong>, it doesn't protect
the <strong class="danger">integrity</strong> of the data itself.

<table class="bordered font-smaller">
<thead>
    <th class="special-bg">Name</th>
    <th class="special-bg">Causes</th>
    <th class="special-bg">Description</th>
    <th class="special-bg">Remedy</th>
</thead>
<tbody>
<tr class="success-bg">
    <td><b>Latent Sector Errors</b></td>
    <td>Head crash, cosmic rays, magnets</td>
    <td>Data gets modified unexpectedly</td>
    <td>Redundancy</td>
</tr>
<tr class="caution-bg">
    <td><b>Block Corruption</b></td>
    <td>Buggy firmware, transfer errors, silent faults</td>
    <td>Requested data is not returned properly</td>
    <td>Detect and recover</td>
</tr>
</tbody>
</table>

<br>

<div class="alert warning-bg centered">

Although <strong class="danger">rare</strong>, these events do <strong
class="warning">occur</strong>, so a modern storage system must <strong
class="caution">account</strong> for these situations.

</div>

---

# Data Integrity: <span class="gold">Checksum</span>

Primary method of ensuring <strong class="danger">data integrity</strong> is computing the
<strong class="caution">checksum</strong> of each block.

- Every time we record a block to disk, we can generate and store a
  <strong class="caution">checksum</strong>.

- Every time we are interested in the <strong class="danger">integrity</strong> of a block, we
  can compare the stored <strong class="caution">checksum</strong> to the computed
  <strong class="caution">checksum</strong>.

<br>

<div class="centered">

<img src="static/img/slides23-integrity-checksum.svg">

</div>

---

# Data Integrity: <span class="gold">Checksum</span> (<i class="muted">Example</i>)

Four byte <strong class="caution">checksum</strong>:

```
0xdead      ->      1101 1110 1010 1101
0xbeef      ->      1011 1110 1110 1111
            ^^        XOR each column
checksum    ->      0110 0000 0100 0010
```

<br>

<div class="alert info-bg centered">

While having the <strong class="caution">checksum</strong> allows us to detect
errors, we can't necessarily correct the <strong
class="danger">corruption</strong> without a redundant <strong
class="info">copy</strong>.

</div>

---

# Data Integrity: <span class="gold">Scrubbing</span>

Once we have these <strong class="caution">checksums</strong>, we need to use
them to detect <strong class="danger">corruption</strong>:

1. We can check the <strong class="caution">checksum</strong> every time we
   read a block.

2. We can also periodically scan the <strong class="primary">file
   system</strong> and check every block (*we call this <strong
   class="success">scrubbing</strong>*)

<br>

<div class="alert info-bg centered">

[TANSTAAFL](https://en.wikipedia.org/wiki/There_ain%27t_no_such_thing_as_a_free_lunch)

</div>

---

# Data Integrity: [ZFS]

<div class="columns">

<div>

- Combines filesystem and volume management.

- Copy-on-write filesystem.

- Supports checksumming using [Fletcher's checksum](https://en.wikipedia.org/wiki/Fletcher%27s_checksum) or [SHA-256](https://en.wikipedia.org/wiki/SHA-2).

- Uses a [Merkle Tree](https://en.wikipedia.org/wiki/Merkle_tree) to store hashes and check the hashes themselves.

</div>

<div class="slide-centered">

<iframe width="560" height="315" src="https://www.youtube.com/embed/Js535LqapFE?si=a1QJSqVyQdZ8sAS2" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
</div>

</div>

[ZFS]: http://open-zfs.org/

---

# Data Integrity: [APFS]

<div class="columns">

<div>

- "Uses a novel <strong class="success">copy-on-write metadata scheme</strong>".

- However, still includes a <strong class="special">fsck</strong> tool for file
  system recovery.

- Implements strong <strong class="warning">full-disk encryption</strong>.

- Support for <strong class="caution">sparse files</strong>.

</div>

<div>

- <strong class="special">Metadata</strong> is <strong
  class="caution">checksummed</strong> but user data is not.

- <strong class="danger">No data redundancy</strong> in file system (*rely on
  block layer systems*).

- <strong class="warning">Uses lightweight clones</strong> when copying files
  rather than duplicate data.

</div>

</div>

[APFS]: https://developer.apple.com/documentation/foundation/file_system/about_apple_file_system
