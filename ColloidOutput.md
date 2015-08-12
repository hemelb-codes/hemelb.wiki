= Objectives
- The format of the output file must be portable and, preferably, binary.
- The layout of the output file must be independent of the number of ranks (optional).
- Enough information should be output to be used as a checkpoint (optional).
== Suggestions
- Use XDR format – for example, use <code> hemelb::io::writers::xdr::[[XdrMemWriter]] </code>
- Use a collective write function from MPI-IO to get information into the filesystem, for example:
<pre><code>
MPI_File_Write_Ordered(fh,
                       buffer[[ContainingXdrDataForLocalParticles]],
                       number[[OfByteOfXdrDataInBuffer]],
                       MPI_CHAR,
                       MPI_STATUS_IGNORE);
</code></pre>
- Output the following fields as a file header:
 - uint32          !Hemelb[[MagicNumber]] (hlb! in ASCII)
 - uint32          !Colloids[[MagicNumber]] (col<EOF> in ASCII)
 - uint32          !Colloid[[VersionNumber]] (1)
- Output the following fields as a header:
 - uint32          number[[OfBytesOfXdrForHeader]]
 - uint32          number[[OfBytesOfXdrPerParticle]]
 - uint64          number[[OfParticlesInSimulation]]
 - LatticeTime     timestep
- Output the following fields per particle:
 - uint64          particleId
 - LatticeDistance smallRadius_a0
 - LatticeDistance largeRadius_ah
 - LatticePosition globalPosition
 - LatticeVelocity velocity
== Plan
SimulationMaster calls [[ColloidController]]::OutputInformation every (e.g.) 500 timesteps.

[[ColloidController]]::OutputInformation delegates to [[ParticleSet]]::OutputInformation.

[[ParticleSet]]::OutputInformation
- (all ranks) use !Xdr[[MemWriter]] to write local particles into xdrBuffer (call Particle::!Write[[ToStream]])
- (all ranks) open output file (append mode)
- (all ranks) force sync so that file pointer is correct on all ranks: MPI_File_Sync;MPI_Barrier;MPI_File_Sync;
- (all ranks) remember the absolute displacement in the file: MPI_File_get_position_shared(&offset); MPI_File_get_byte_offset(offset, &start[[OfHeader]])
- (all ranks) set file view disp=number[[OfBytesOfXdrForHeader]], etype=MPI_CHAR, filetype=MPI_CHAR
- (all ranks) force sync so that view is set on all ranks before write begins: MPI_File_Sync;MPI_Barrier;MPI_File_Sync;
- (all ranks) call MPI_File_Write_Ordered(xdrBuffer, number[[OfXdrBytesInBuffer]])
- (all ranks) force sync so that file is correct size: MPI_File_Sync;MPI_Barrier;MPI_File_Sync;
- (all ranks) remember the relative offset in the file: MPI_File_get_position_shared(&offsetEOF)
- (all ranks) set file view disp=start[[OfHeader]] type=MPI_CHAR, filetype=MPI_CHAR
- (all ranks) force sync so that view is set on all ranks before write begins: MPI_File_Sync;MPI_Barrier;MPI_File_Sync;
- (rank == 0) use !Xdr[[MemWriter]] to write header information to xdrBuffer
- (rank == 0) MPI_File_write(xdrBuffer, start[[OfHeader]], number[[OfBytesOfXdrForHeader]])
- (all ranks) close output file
== Other requirements
Meta-data stored in io::formats::colloids.h
<pre><code>
static const uint16 number[[OfBytesOfXdrForHeader]] 24;
static const uint16 number[[OfBytesOfXdrPerParticle]] 56;
</code></pre>
== Performance and scaling
- each rank only writes locally owned particles
- no global communication except collective IO and "sync;barrier;sync" to ensure data is written to filesystem
- single episode of collective IO for all particle data enables maximum optimisation in MPI-IO
== Extensibility
- new fields can be added to header in future; reader uses first two bytes to determine where particle data starts in the file and may choose to interpret only some of the header bytes.
- new fields can be added to particle data; reader uses field in header to determine the length of each particle record in the file and may choose to interpret only some of the particle data bytes.
- output from multiple timesteps can be stored in the same output file