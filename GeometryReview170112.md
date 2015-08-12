h2. Review of Geometry namespace from 17 Jan 2012 


Prepared for trac ticket #43

(One or two, relating to comments only, I already did, marked with (D) )

These are a review of content of all the files in /geometry, as at changeset b8b2c610fccd, rather than a change-by-change review.

h2. GeometryReader.h 


I recommend we give each class it's own file -- it's best practice to do this even if it results in many small files, I have been taught.

Are these "readresult" classes not just models of the geometry proper. If so, I suggest we rename them to just 'geometry', 'GeometryBlock', 'GeometrySite'. 

There are a multiplicity of models of site, block etc in the code. These should probably be reconciled.

h3. !Site[[ReadResult]] 


//!Site[[ReadResult]]()// : should use some consistent NO_VALUE macro for all undefined values, rather than -1. in some places and BIG_NUMBER3, and NO_VALUE
(D) I am amending and adding some comments to appear in documentation
Per our policy, this has methods, so should be declared class not struct.

h3. !Geometry[[ReadResult]] 
 

bad idea to have two data members differering only by case (//blocks// and //Blocks//)
//voxel_size//: this should be a PhysicalDistance, with a typedef in units.h
//!Get[[BlockCount]]//: memoize? (Or declare blocks const and add a constructor, then compiler might be able to memoize -- ditto !Get[[SitesPerBlock]] and blockSize)
Per our policy, this has methods, so should be declared class not struct.

(D): //!Get[[BlockIdFromBlockCoordinates]] //: Modify out of date comments regarding commonise with !Global[[LatticeData]], as that no longer exists, to refer to LatticeData, and make a Doxygen @todo

(D): //!Get[[SiteIdFromSiteCoordinates]] //: Removed the TODO, as it looks like this has been done.

h3. GeometryReader 


//BlockLocation //: prefer typedef typename vector3D<site_t> BlockLocation

//preambleBytes //: comment is out of date with value, please amend, and if defined via an expression, create constants for each component of the expression, then make the expression
reference the constants. Should this not be PREAMBLE_BYTES, per our policy.
Data members topologyRank, currentComm, topologyComm, participate[[InTopology]] etc, all need !//! Doxygen comments.

h2. GeometryReader.cc 


=== GeometryReader (Constructor)=== 

Is the comment out of date? Would all this MPI-handling not be better in Topology or Net?

h3. ~GeometryReader (Destructor) 
 

Fine

h3. !Load[[AndDecompose]] 


Make this part of the constructor. I doubt the class is meant to be reusable for loading multiple files.

The none error state should not be assumed to be zero -- use error!=MPI_SUCCESS instead of error!=0

Use accessStyle.c_str() not &accessStyle[0] etc, for many places here to get a c-style string from a std::string.

sites[[PerBlock]] - this variable name reads like a scalar sites per block. Call it sites[[OnEachBlock]]? Consider making it a vector rather than a C-style array.

Ditto bytes[[PerBlock]], proc[[ForEachBlock]] -- and have ReadHeader take vector<>&s

Consider promoting bytes[[PerBlock]], proc[[ForEachBlock]], sites[[PerBlock]] to data members. (They're copied around a lot.)

Suggest to call proc[[ForEach]] block principal[[ProcForEachBlock]] to indicate that blocks will also be read on neighbours.

Consider using push_back as you fill these rather than preallocating (push_back isn't too expensive, c.f. preallocation, as it is amortized constant time, and is, I think, a little safer.)

Comment of "Optimise" -- what does this mean? Make this clearer or remove.

Make a shouldValidate() method, which currently just delegates to log::Logger::ShouldDisplay<log::Debug>().

h3. ReadPreamble 
 

Please explain in a comment why it's better to read on one process, then broadcast, rather than have each processor read the preamble. (Latter seems slightly cleaner, but relies on the FS not to block, I guess.) 

h3. ReadHeader 


Here we could use a push_back instead of the array assign.

h3. !Read[[InLocalBlocks]] 


Expand the commenting, e.g. with a Doxygen comment structure.

Suggest to call this ReadBlocks or !Read[[BlocksWithHalo]] to explain why it's different from the proc[[ForEachBlock]].

max[[BytesPerBlock]] -- make this a method of readingResult, get those magic numbers explained as constant members of max[[BytesPerBlock]]

h3. !Read[[InBlock]] 
 

This process, by which each block is read once, and then communicated to the procs need it cos of a halo, is quite subtle, and needs more comments. -- particularly in light of the fact that the reading proc might not be one that actually needs it, which is a bit off-putting, but makes sense from a load balancing point of view.

This method really needs a proper Doxygen comment block showing the meaning and intent in/out of each parameter. @param foo [in]

Put a comment on readingCore explaining that the readingCore for a block need not be one where it is actually used.

Put a comment next to neededHere that it has been created due to C-MPI not being const correct, call it non[[ConstNeededOnThisRank]] instead.

There might be a refactor here, to put needed[[OnThisRank]], !Decide[[WhichBlocksToRead]], and so on, into methods returning bool to use in this switch. 

h3. ParseBlock 


Why the clear() statement? Surely nothing has set Sites so far? Needs a comment, or to be removed.

h3. ParseSite 


Make a comment that this is return-by-copy, both here and in the !Site[[ReadResult]] header, so that people know not to create free-store objects in !Site[[ReadResult]] if it is ever changed.

Use of BIG_NUMBER2 and -1 as undefined flags -- I'm proposing that we replace all of these with consistent global constants, see [[[UndefinedValueAudit]]]

Use of "side-effect-if" statements is now considered bad style, though it used to be popular. Methods called in if statements should be called with primary intent the boolean returned, not primary intent the side effects of the call on the class.

E.g. prefer 
<pre><code>
result=something.do_stuff();
if (result) {
  dosomethingelse();
}
</code></pre>

to

<pre><code>
if (something.do_stuff()) {
  dosomethingelse();
}
</code></pre>


h3. !Get[[ReadingCoreForBlock]] 


Needs a comment: the intent of this method is to share out reading evenly amongst all of the reading group, regardless of whether a process will use a block itself for LB.

If I understand correctly, the currentComm is smaller than the reading block only if we're using a multimachine topology? If so, confirm in a comment.

h3. !Validate[[AllReadData]] 


Comment to the effect that this is used iff the logger is in debug node. 

Node that the if(debug) occurs twice, here, and at the call-site. Pick one -- I suggest at the call-site only.===

Consider using C++ vectors and push-back for this method.

h3. !Decide[[WhichBlocksToRead]] 


Doxygen comment is out of date. Remove the extraneous @param for i[[GlobLatDat]].

Put doxygen commentary for each parameter, including doxygen syntax for in/out parameters. @param foo [in]

Rename unit[[ForEachBlock]] to proc[[ForEachBlock]], as that is the name used in other methods (and I'm recommending it be made a data member in any case.)

Rename the method to !Blocks[[OnThisProcessorIncludingHalo]] or similar.

h3. BlockDecomposition 


The order of parameters (input, output) here is the reverse of the convention for the rest of this file, and compatible with the convention in our [[[CodingConventions]]] wiki page. A consistent choice must be made, and applied throughout.

If I read correctly, this method and its callees don't actually invoke parmetis -- the "optimise" cycle does that. So the comment here is misleading.

The block[[CountPerProc]] docblock field is inconsistent with the actual parameter fluid[[SitePerBlock]].

h3. !Validate[[ProcForEachBlock]] 


I would recommend to move the test-for-debugging to the callsite, rather than here, to be consistent with !Validate[[AllReadData]].

h3. DivideBlocks 


Doxygen @param entries here are inconsistent with the method signature, and need documentation.

Where in the literature does this algorithm come from? Cite it in the source code.

Add a comment that this is just a seed, and parmetis will try to do better.

Recommend to move this, and other decomposition related code, into a geometry::decomposition namespace, in separate classes -- 
one class for the seed decomposition and one class for the parmetis decomposition.

h3. Expand 


The intent in and intent out parameters are all mixed up. Reorder according to our convention.

The limit clause in the main for statement -- use explicit parentheses rather than rely on operator precedence, for readability.

h3. !Optimise[[DomainDecomposition]] 


Add a docblock explaining why we need a two-pass decomposition, rather than using just parmetis.

Consider moving all of the parmetis decomposition code into a separate class, within the above-suggested decomposition namespace.

h3. !Get[[HeaderLength]] 


This looks redundant -- looks like it belongs in !Geometry[[ReadResult]] in the header file.

h3. !Get[[SiteDistributionArray]] 


Make a shouldValidate() method, which currently just delegates to log::Logger::ShouldDisplay<log::Debug>().

The //Firstly comment is wrong -- it belongs on the next for loop -- the loop it comments is just zeroing the array. Possibly could use some C++ vectors here.

Why do we miss out the rank zero process in the sum of the second for loop? Comment.

Why is vertexDistribution offset by one? Is this a parmetis thing? Comment.

The fact that we're hoping to get the same result on all cores probably suggests we can do something cleverer, but I can't immediately see what.

h3. !Get[[FirstSiteIndexOnEachBlock]] 


This method starts with an array copy, which would be neater if it was a C++ vector. We could do a vectorising sweep through the whole class and it would be well shorter.

This method is using -1 as an unset flag -- again, recommend to use an undefined value constant.

h3. !Get[[AdjacencyData]] 


Needs a coment.

<pre><code>
++totalAdjacencies;
adj.push_back((idx_t) neigh[[GlobalSiteId]]);
</code></pre>

Isn't "totalAdjacencies' redundant here? I.e. always the same as the size of adj?
Comment about "prefix operator" -- strongly recommend to avoid ++side effect inside array indexing. -- increment as a separate statement.

h3. CallParmetis 


Needs a preceding docblock.

Make it clear which params are input/output. Can none of these be const?

the debug block -- use comments to explain what all these bits mean. Probably clearer to write a binary number than 1 | 2 | 4 !

h3. !Validate[[GraphData]] 


Check for debugging in callsite, not here.

h3. !Get[[MovesList]] 


Use of BIG_NUMBER2 -- this should be an undefined value constant.

h3. RereadBlocks 


This, and the other two "move" methods, should probably be wrapped together into a moves interface which the parmetis handler class can be a client of.

h3. ImplementMoves 


Looks fine. Use the shouldValidate() method if it gets made.

h3. !Convert[[TopologyRankToGlobalRank]] 


Looks like a bug generator -- can't we make a safer solution using MPI Communicators?

h2. VolumeTraverser.h 


This should be rewritten to conform to the standard library iterator contract. (e.g. use operator++ for TraverseOne, comparators etc.) That way, standard library iterator idioms for map, copy, search, etc, could be used.

h2. BlockTraverser.h 


h3. BlockData 


Give this its own file. It's best to give each class its own file, (also with GeometryReader.h).

h3. BlockTraverser 


Use Doxygen @override syntax to explain which methods are overriding VolumeTraverser, which are fulfilling interface obligations, etc.

h2. Site.h 


h3. InnerSite 


Don't like the word inner -- this is just a base for it's const-ness variability. Suggest "

templating over constness: I don't like this. Can we really not think of anything cleaner? [[InnerSite]] doesn't have any non-const methods, so I don't at the moment see what the difference between Site and [[ConstSite]] is.

I also worry about the fact that site is still just indexing in to different arrays in the lattice data - e.g. the cut distances are a separate array from the site datas. I would prefer [[LatticeData]] to be an array of site objects - I get the feeling that keeping all of the information about a given site together in memory might cache better, though we'd have to measure it.

h2. LatticeData.h 


Overall, we have the approach of keeping data in lattice data, and then wrapping it in site, so that the logical methods of Site delegate to [[LatticeData]]. Would it work better to make the canonical store be an array of Site objects storing their own information? If not, can you motivate why with a comment, since the current approach feels clunky.

h3. NeighbouringProcessor 


//SharedFCount// -- really? This is the count of F-distributions, not of sites? I.e. the count of lattice displacements times the number of sites? Would make more sense to store the count of sites and multiply. [[I | will edit this note when I get to the usage sites]].

h3. LatticeData 


//InnerSite// -- these friend statements should have a comment as to what the friended classes are and why they need to be friended.
All these methods and data members should have Doxygen explanations - use //! syntax to keep it readable...

//f_recv_iv// -- old style naming conventions.
//fNew// //fOld// -- name as distributionOld, distributionNew instead, rather than 'f'. I think we should try to avoid talking about "fs" in comments and variable names, and use a term such as lattice boltzmann distribution field.
//Blocks// -- private data member with leading capital doesn't follow name convention

h2. LatticeData.cc 


h3. !Process[[ReadSites]] 


<pre><code>
if (block[[ReadIn]].Sites.size() == 0)
</code></pre>
would be better with a block[[ReadIn]].has[[AnySites]]() method, and anyway, since the only thing you do is iterate over sites, this statement is redundant.

This would be prettier if blockTraverser was a proper STL compliant C++ iterator, then we could do this with an STL map. 

Suggest to create !Process[[ReadBlock]] and !Process[[ReadSite]] methods, pulling out the content of the loop.

Block IsEmpty test -- this seems really wrong. Since the only block constructor constructs with allocating the contiguous index data, how can it be that there is a block. And if there is a block there, assigning to it from a new local block seems likely to create a bad state. Looks like this should be a push_back, and remove the preallocation of empty blocks at the beginning of !Process[[ReadSites]]. Anyway, this use of create-then-copy looks bad to me. Doesn't siteTraverser.!Get[[CurrentIndex]]() increase in steps of one? It looks like it does to me.

Use of BIG_NUMBER2 to flag un-defined rank, see my usual comments about this.

h3. !Populate[[WithReadData]] 


Pull the inside of the two loops into a single separate method, DRY up the repeated code.

h3. !Collect[[GlobalSiteExtrema]] 


!Vector3D has a [] method to access x,y,z, so the 0,1,2 explicit repetition can be folded into a for loop from 0 to 2.

h3. !Initialise[[NeighbourStuff]] 


Rename this method. "Stuff" is bad.

"l" as loop index. Rename to longer varname, e.g. latticeDisplacement

sharedF[[LocationForEachProc]] : the data in here seems to be an x,y,z coordinate, then a lattice displacement index. This should be created as a struct of some kind, and wrapped with accessor methods, rather than just sending a bunch of bytes. The comms in this and the next three methods doesn't seem totally robust.

h3. !GetX/Y/Z[[SiteCount]]/BlockCount 


Make methods which return reference to the vectorised count, avoid this repetition. (E.g. 
<pre><code>
const Vector3D<site_t> & [[GetSiteCount]]() const { return sites; }
</code></pre>

In general, dumb accessors like this and the following several, should be defined, in my opinion, in the header file for easier inlining.

h3. !Get[[ProcIdFromGlobalCoords]] 


Use of BIG_NUMBER2. We need to decide how to proceed with this.

h3. !Is[[ValidBlock]] 


Long set of short-circuit boolean ands. Multi-return approach is more readable, I think.

h3. !Set[[NeighbourLocation]] 


Even though the arguments are atomic types, I still say put const, as it expresses intent and may optimise better. Also, put in header for inlining.

