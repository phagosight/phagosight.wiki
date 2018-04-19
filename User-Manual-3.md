
<h1>Tracking Neutrophils with PhagoSight: 3</h1>
  <h2>Contents</h2>
<div>
<ul>
<li>Displaying the Track</li>
</ul>
</div>

<h2>Displaying the Tracks</h2>
<img vspace="5" hspace="5" width="400" src="https://github.com/phagosight/phagosight/blob/master/figures/tracksZebF1.png"> <br>
<img vspace="5" hspace="5" width="400" src="https://github.com/phagosight/phagosight/blob/master/figures/tracksZebF2.png">       <br>   
<img vspace="5" hspace="5" width="400" src="https://github.com/phagosight/phagosight/blob/master/figures/tracksZebF3.png">   <br>

<p> In many cases it is better to display the tracks so that the user can visualise the outcome of the tracking process. This not only helps to validate
    the tracking process, but also to be able to visualise many inherent characteristics of the migration process for that particular dataset.</p>


<p>Measurements can be extracted directly from the handles, but this requires some knowledge of matlab but the field handles.distanceNetwork
contains a summary of many measurements:
</p>

<pre class="codeinput">disp (handles.distanceNetwork)

</pre><pre class="codeoutput">
        perHop: [8x15 double]
        numHops: [9 9 9 9 9 9 9 9 9 9 9 9 9 9 4]
    totPerTrack: [1x15 double]
    maxPerTrack: [1x15 double]
     avPerTrack: [1x15 double]
     biasedMean: 0.4367
      biasedStd: 0.2431

</pre>
    
  <p><b>handles.distanceNetwork.perHop</b> is a matrix where the distance of every 
"hop" (that is the movement of an individual neutrophil from frame to frame) 
is stored, it follows the same structure as finalNetwork.</p>


        
<p>
    <b>handles.distanceNetwork.numHops</b> records the number of hops of each track
</p>


<p>
    <b>handles.distanceNetwork.totPerTrack</b>, <b>maxPerTrack</b> and <b>avPerTrack</b> contain 
the total distance, maximum distance of one hop and average hop distance 
per track.
</p>
    
    

<p>To plot the tracks you can use the command "plotTracks". For example to plot all the tracks in [X, Y, Z] use:</p>
<pre class="codeinput">plotTracks(handles,-2);
view(45,45)

</pre>
<img vspace="5" hspace="5" src="https://github.com/phagosight/phagosight/blob/master/figures/trackingManual3_01.png"> 
    <p> "view" sets the angle of view since these are 3D plots.  To plot in [X,Y,time] where the z axis is time and grows upwards use:
</p><pre class="codeinput">clf
plotTracks(handles,2);
view(45,45)

</pre><img vspace="5" hspace="5" src="https://github.com/phagosight/phagosight/blob/master/figures/trackingManual3_02.png"> 
    <p>"clf" clears the previous plot before plotting the next one. You can select which tracks to plot, or only a subset, the large
ones, for instance
</p><pre class="codeinput">clf
plotTracks(handles,2,[1 4 9]);
view(45,45)
</pre><img vspace="5" hspace="5" src="https://github.com/phagosight/phagosight/blob/master/figures/trackingManual3_03.png"> 
    <p>selects only the tracks [1, 4, 9] or to select those that have more than 5 hops in length:</p>
    <pre class="codeinput">clf
plotTracks(handles,2,handles.distanceNetwork.numHops&gt;5);
view(45,45)

</pre><img vspace="5" hspace="5" src="https://github.com/phagosight/phagosight/blob/master/figures/trackingManual3_04.png"> 
    <p>These are 3D plots, you can rotate them with the mouse or through the command line:</p><pre class="codeinput">view(0,0)
</pre><img vspace="5" hspace="5" src="https://github.com/phagosight/phagosight/blob/master/figures/trackingManual3_05.png"> <pre class="codeinput">view(10,10)
</pre><img vspace="5" hspace="5" src="https://github.com/phagosight/phagosight/blob/master/figures/trackingManual3_06.png"> <pre class="codeinput">view(25,25)
</pre><img vspace="5" hspace="5" src="https://github.com/phagosight/phagosight/blob/master/figures/trackingManual3_07.png"> <pre class="codeinput">view(80,80)
</pre><img vspace="5" hspace="5" src="https://github.com/phagosight/phagosight/blob/master/figures/trackingManual3_08.png">



