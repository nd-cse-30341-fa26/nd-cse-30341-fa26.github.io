---
title: "Notebook 23: Consistency and Integrity"
description: "Consistency and Integrity"
author: Peter Bui
keywords: notebook,osp,file systems,consistency,integrity"
url: https://pnutz.h4x0r.space/courses/cse.30341.fa26/notebook23.html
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
class="success"> ___________________</strong>, that is be accessible in the future.
Unfortunately, some events can lead to <strong
class="danger"> ____________________</strong> on-disk structures:

<img
src="https://upload.wikimedia.org/wikipedia/commons/3/3b/Windows_9X_BSOD.png"
class="float-right">

---

# Crash Consistency: <span class="gold">Lack of Atomicity</span>

<div class="centered margin-top-0-5">

<img src="static/img/slides23-consistency-atomicity-blank.svg">

</div>

Suppose we want to **append to existing file**.  We will need the following:

---

# Crash Consistency: <span class="gold">Scenarios</span>

> What happens if **only certain data** is written?

<table class="bordered">
<thead>
    <th class="danger-bg">Data Bitmap</th>
    <th class="warning-bg">Data Block</th>
    <th class="caution-bg">Inode Table</th>
    <th class="success-bg">Consistent?</th>
    <th class="info-bg">Outcome</th>
    <th class="special-bg">Fixable?</th>
</thead>
<tbody>
<tr class="centered">
    <td class="danger-bg"><b>&nbsp;</b></td>
    <td class="warning-bg"></td>
    <td class="caution-bg"></td>
    <td class="success-bg"></td>
    <td class="info-bg" width="250px"></td>
    <td class="special-bg" width="250px"></td>
</tr>
<tr class="centered">
    <td class="danger-bg"><b>&nbsp;</b></td>
    <td class="warning-bg"></td>
    <td class="caution-bg"></td>
    <td class="success-bg"></td>
    <td class="info-bg" width="250px"></td>
    <td class="special-bg" width="250px"></td>
</tr>
<tr class="centered">
    <td class="danger-bg"><b>&nbsp;</b></td>
    <td class="warning-bg"></td>
    <td class="caution-bg"></td>
    <td class="success-bg"></td>
    <td class="info-bg" width="250px"></td>
    <td class="special-bg" width="250px"></td>
</tr>
<tr class="centered">
    <td class="danger-bg"><b>&nbsp;</b></td>
    <td class="warning-bg"></td>
    <td class="caution-bg"></td>
    <td class="success-bg"></td>
    <td class="info-bg" width="250px"></td>
    <td class="special-bg" width="250px"></td>
</tr>
<tr class="centered">
    <td class="danger-bg"><b>&nbsp;</b></td>
    <td class="warning-bg"></td>
    <td class="caution-bg"></td>
    <td class="success-bg"></td>
    <td class="info-bg" width="250px"></td>
    <td class="special-bg" width="250px"></td>
</tr>
<tr class="centered">
    <td class="danger-bg"><b>&nbsp;</b></td>
    <td class="warning-bg"></td>
    <td class="caution-bg"></td>
    <td class="success-bg"></td>
    <td class="info-bg" width="250px"></td>
    <td class="special-bg" width="250px"></td>
</tr>
</tbody>
</table>

---

# Crash Consistency: <span class="gold">FSCK</span>

<div class="columns-1-3">

<div class="centered">

To recover from such scenarios, we can use the <strong class="special">
____________________</strong> to repair the <strong class="primary">file
system</strong> (*usually runs at startup or before a device is mounted*).

</div>

<div class="font-smaller">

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

# Crash Consistency: <span class="gold">Journaling</span>

---

# Crash Consistency: <span class="gold">Data Journaling</span>

To speed up <strong class="special">file system checking</strong>, we can use a
<strong class="caution"> _____________________</strong> to record our intentions
and then perform those changes:

<br>

<div class="centered">

<img src="static/img/slides23-consistency-data-journaling.svg">

</div>

1. <strong class="success"> ___________________</strong>: Write contents of transaction to log.

    <br>

2. <strong class="caution"> ___________________</strong>: Write transaction commit block to log.

    <br>

3. <strong class="danger">  ___________________</strong>: Write the contents of update to disk.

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
    <td width="650px">&nbsp;</td>
</tr>
<tr class="caution-bg">
    <td><b>Journal Commit</b> completed</td>
    <td width="650px">&nbsp;</td>
</tr>
<tr class="danger-bg">
    <td><b>Checkpoint</b> completed</td>
    <td width="650px">&nbsp;</td>
</tr>
</tbody>
</table>

---

# Crash Consistency: <span class="gold">Metadata Journaling</span>

Unfortunately, <strong class="caution">data journaling</strong> is slow since we have to
perform <strong class="danger">double the amount of writes</strong>.  Instead, we can only
<strong class="warning">journal the metadata</strong>:

<br>

<div class="centered">

<img src="static/img/slides23-consistency-metadata-journaling.svg">

</div>

1. <strong class="warning"> ______________________</strong>: Write data to final location.
2. <strong class="success"> ______________________</strong>: Write begin transaction block.
3. <strong class="caution"> ______________________</strong>: Write transaction commit block.
4. <strong class="danger">  ______________________</strong>: Write metadata to final location.
5. <strong class="info">    ______________________</strong>: Mark transaction free.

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
    <td class="centered"><b>Latent Sector Errors</b></td>
    <td>Head crash, cosmic rays, magnets</td>
    <td>Data gets modified unexpectedly</td>
    <td width="400px">&nbsp;</td>
</tr>
<tr class="caution-bg">
    <td class="centered"><b>Block Corruption</b></td>
    <td>Buggy firmware, transfer errors, silent faults</td>
    <td>Requested data is not returned properly</td>
    <td width="400px">&nbsp;</td>
</tr>
</tbody>
</table>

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
checksum    ->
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

<br>

1. <b>________________________________________________________________</b>

    <br>

2. <b>________________________________________________________________</b>

    <br>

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
