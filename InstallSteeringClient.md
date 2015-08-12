h2. How to install and run the steering client 


The HemeLB steering client is at source:Tools/visclients

To setup the steering client, you need to:

h3. Install 'ant' 

<pre><code>
which ant
</code></pre>
.. if nothing, then consult http://ant.apache.org/manual/install.html or use apt or port etc.

h3. Build and install JOGL 

<pre><code>
cd <hemelb>/Tools/visclients
cd dependencies/jogamp
cat README
</code></pre>
follow instructions:
<pre><code>
git clone git://jogamp.org/srv/scm/gluegen.git gluegen
git clone git://jogamp.org/srv/scm/jogl.git jogl
cd gluegen/make
ant
cd ../../jogl/make
ant
</code></pre>

h3. Build the steering client 

Ensure that you have defined an environment variable `HEMELB_SRC` which points at the `Code` directory in the main repository.
<pre><code>
cd ../..
ant
</code></pre>

h3. Run the steering client 

<pre><code>
java -jar lib/visclient.jar
</code></pre>

* click main window
* use connection menu to set hemelb host and port
* use connection menu to connect

h3. Develop the steering client 

Load the eclipse project at source:Tools/visclient/.project

