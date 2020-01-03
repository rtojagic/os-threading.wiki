# Glossary

##### Atomic operation

An operation acting on *shared* memory is **atomic** if it completes in a single step relative to other threads. Operations can be made atomic using synchronized blocks. We will differ two classes of atomic operations: **prime** and **complex**.

Prime atomic operations are the most basic operations on memory: read *or* write.

Complex atomic operations are that consisting of multiple *prime* operations but enforced to execute within a single step relative to other threads.