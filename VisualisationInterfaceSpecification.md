h2. Visualisation Interface Specification 


For the purposes of the CRESTA CCS/DLR visualisation collaboration, here is a draft design document.
The "application" refers to HemeLB. The "Library" refers to a library encapsulating DLR volume visualisation tool.

h3. Overview 


This version 0.1, much remains to be decided.

The DLR visualisation tool will be abstracted as a library which can be linked to by the HemeLB executable, and which provides
an interface for volume rendering. 

In the below, the <code>dlr::visualisation::DLRVis</code> can be changed for whatever namespace and class name DLR would like.

Fang will write appropriate Wrappers so that the DLR tools can be used as a library in this way.
The HemeLB team will modify HemeLB to call this interface in due course.
Fang's development should occur using a mock application which she will develop. (Just some dummy data or something)

The library will provide the following interface:

h3. Initialisation 



A constructor, of the form:

<pre><code>
namespace dlr{
   namespace visualisation{
      DLRVis * DLRVis::DLRVis([[SiteList]] * siteList,Rank rank,Size size, Configuration * config)
   }
}
</code></pre>

* Configuration will contain such information as desired frame rate, IP address for the front-end, etc, to be defined by DLR
  * This might be minimal if configuration is received from the front end, possibly only an address is needed.
* Rank and size are MPI_COMM_WORLD rank and size for this backend process.
* siteList will be an array defining the coordinates, in global space, of the sites allocated to this processor.
  * This will be called by each process in the back end, it is up to the library to share this information as it sees fit.
  * SiteList is proposed to be a std::vector of three-tuples of double precision coordinates.
    * std::vector<dlr::visualisation::Coordinate>, struct Coordinate { int x; int y; int z; }
    * Or should it be a C-style array?
  * The sites will not be in any particular order, as HemeLB data is defined as a sparse array.
  * The memory in siteList will not be deleted by the application or the library for the lifetime of the created instance.

h3. At each time step of the simulation 


<pre><code>
DLRVis::Visualise([[FlowBuffer]] * flowBuffer)
</code></pre>

* This might be asynchronous or blocking, this is up to the DLR to define
* This will be called every timestep, but at some time steps may do nothing.
* Flow buffer will describe the data to be visualised.
  * Will be a std::vector of three-tuples of double precision velocities
    * std::vector<Coordinate >
    * Or should it be a C-style array?
  * In the same order as the coordinates delivered in initialisation
  * Should this also include pressure information?
  * This memory will not be deleted or rewritten by the client application until the next call to <code> Visualise( ) </code> (?)
* It is during this method that front- and back- ends of the visualisation will communicate
  * To send image fragments to the front- end
  * To receive viewport information from the front-end