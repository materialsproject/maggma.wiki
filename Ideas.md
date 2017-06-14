Ideas for how this should all work.
# Basic Requirements
* MPI Parallelizable
* Parallelization encapsulated for authors making builders
* Some sort of incremental functionality that is encapsulated
* Auto-translation of source files into MongoMock collections
* Storable as a mongo document


# Basic Constraints
* All builders should expect mongo style collections
* Producer consumer framework