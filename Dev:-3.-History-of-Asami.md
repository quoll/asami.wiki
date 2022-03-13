These are a series of blog posts that provide context for the decisions made designing Asami storage, along with some details of implementation:

- [Asami Background](https://dev.to/quoll/asami-7ll). Describes the structure of Mulgara, which is the forerunner of Asami.
- [Asami Background #2](https://dev.to/quoll/asami-background-2-851). Further detail on Mulgara, with a focus on the index structures.
- [Asami](https://dev.to/quoll/asami-3fi7). History of the Asami project, the growth in functionality, and how querying interacts with storage, and the basics of the `Graph` storage protocol.

These posts still require some revision. They have been released as a blog to make episodic releases easier to manage, but ultimately they should be copied into this space.

### Initial Code
Asami was initially a simple store intended to support Naga. This required join operations and projection, with all of the data residing in memory.

The first [public presentation of Naga](https://youtu.be/8rRzESy0X2k?list=PLZdCLR02grLofiMKo0bCeLHZC0_2rpqsz) was in 2016, and the entirety of Asami was found in [a directory with just 2 namespaces](https://github.com/threatgrid/naga/tree/d149904da8ecb510ddbbb5b73824c74da4b05d77/src/naga/storage/memory).
