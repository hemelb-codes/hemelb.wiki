<!-- Name: ChangeLog -->
<!-- Version: 3 -->
<!-- Author: miguel -->
# HemeLB's change log

== Since release 1.0 == 
 * When specifying extractable properties in your XML file, use "traction" and "tangentialprojectiontraction" instead of "tractionvector" and "tangentialprojectiontractionvector". 
 * GMY file format has been updated to version 3. Old discretisations may need recomputing.
 * New section added to XML file:

    <initialconditions> 
       <pressure> 
          <uniform value="80.0" units="mmHg"/> 
       </pressure> 
    </initialconditions>   
