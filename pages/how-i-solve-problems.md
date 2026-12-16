# How I Solve Problems

[← Back to home](../README.md)

## Why Reflective Problem Solving Matters
Looking back at how I fixed a problem helps me see which steps were useful and which I could do better next time. In IT, an employer would expect a technician to stay calm, work in a logical order, record what they did and explain it clearly to others.

## Problem Map

### The Problem
During an ESP lesson with Pete, I had issues with Solid State Drives not showing up on our workstations when trying to add them to a storage pool.

### What I Tried Step by Step

| Step | What I checked or did                                                      | What I found                                            | What it told me                                                                 |
| ---- | -------------------------------------------------------------------------- | ------------------------------------------------------- | ------------------------------------------------------------------------------- |
| 1    | SATA and power connections to the drives                                   | The cables were properly connected                      | That it was not a physical issue, and was most likely software related. |
| 2    | DISKPART and Disk Management                                               | The drives were recognised                              | The computer could see them, so the problem was not that they were missing      |
| 3    | What was already on the drives                                             | They had a different format on them from previous use   | This was why they were recognised but not usable in the storage pool            |
| 4    | Cleared the drives by going into disk management and erased the partitions | They then appeared as an option to add to the storage pool | The issue was indeed software related and was easily fixed by a quick clean     |

### Lessons Learned
I learned that a storage drive can be recognised by the computer but still not be available for a storage pool, because it has old partitions on it.

## Evaluating My Approach

### What Worked Well
Checking whether the drives were recognised, then erasing their old partitions, was a logical way to solve this problem.

### What Could Be Improved
Checking the cables took a bit of time, so next time I would open Disk Management first because if the drives show up there they are already being detected.

### Advice I Would Give Others
1. Check whether the drives show up in Disk Management or DISKPART.
2. Look for old partitions on them.
3. Make sure you have the right drive and nothing on it is needed before you erase it.

## Comparing My Approach to STAR

- **Situation:** In an ESP lesson with Pete, the SSDs on our workstations were not showing up when we tried to add them to a storage pool.
- **Task:** I needed to get the drives to appear so they could be added to the pool.
- **Action:** I checked the SATA and power cables, checked DISKPART and Disk Management, looked at what was on the drives, then erased the old partitions.
- **Result:** The drives then appeared as an option to add to the storage pool.

**How my approach compares:** I already worked through the problem in a logical order. STAR made me notice that I should also be clear about the goal and record how I confirmed the result.
