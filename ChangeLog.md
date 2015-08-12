h2. Since release 1.0 
 
* When specifying extractable properties in your XML file, use "traction" and "tangentialprojectiontraction" instead of "tractionvector" and "tangentialprojectiontractionvector". 
* GMY file format has been updated to version 3. Old discretisations may need recomputing.
* New section added to XML file:
<pre><code>
<initialconditions> 
   <pressure> 
      <uniform value="80.0" units="mmHg"/> 
   </pressure> 
</initialconditions>   
</code></pre>
