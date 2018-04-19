<h1>Visualisation Tools</h1><!--introduction-->
          
 <p>The tracks that have been generated contain a large amount of information: velocity, angles, meandering indices (ratios), etc. which in some cases can be very important for a thorough analysis but it may not always be easy to observe.</p>
 <!--/introduction--><h2>Contents</h2>
 <div>
     <ul>
   <li><a href="#2">plotTracks</a></li>
   <li><a href="#4">typeOfPlot for plotTracks</a></li>
   <li><a href="#7">frameToPlot</a></li>
   <li><a href="#8">micronsPerPixel and framesPerSec</a></li>
   <li><a href="#9">Selected examples of plotTracks in X,Y,T</a></li>
   <li><a href="#13">Adding labels to the tracks</a></li>
   <li><a href="#14">Large number of tracks</a></li>
   <li><a href="#17">plotting in X,Y,Z</a></li>
   <li><a href="#18">plotTrackStats</a></li>
   <li><a href="#19">typeOfPlot for plotTrackStats</a></li>
   <li><a href="#21">Single track plots</a></li>
   <li><a href="#22">Multiple track plots</a></li>
   <li><a href="#33">Number of Turns</a></li>
   <li><a href="#23">Polar plots</a></li><li><a href="#24">Tracks as events</a></li>
     </ul>
 </div>
 <p>We have developed a large collection of visualisation tools to plot the tracks and some statistical measurements derived from the tracks in several useful ways. These tools are divided in 2 commands: plotTracks and plotTrackStats.</p>
          
 

<img  vspace="5" hspace="5" src="https://github.com/phagosight/phagosight/blob/master/figures/floatingTracks.gif" alt=""> 

          

          
 <h2>plotTracks<a name="2"></a></h2>
 
 <p>The command plotTracks was briefly introduced in one of the previous chapters, it will be used to display the tracks as a three-dimensional plot of lines, using either the X,Y,Z coordinates or the X,Y,T coordinates. The parameters that can be used as input for the function follow this structure:</p>
 
 <pre class="codeinput">
  plotTracks(handles,typeOfPlot,frameToPlot,micronsPerPixel,framesPerSec)
</pre>

 <p>handles is the output of NeutrophilAnalysis.</p><h2>typeOfPlot for plotTracks<a name="4"></a></h2><p>typeOfPlot is a single number that will define the way the data is displayed. The number can be between 1 and 14 and can be negative or positive. The following list explains the type of plots:</p><pre>   1  = highlights longer (in distance) branches
   2  = highlights faster branches
   3  = highlights longer (in number of frames) branches
   4  = highlights shorter branches
   5  = highlights slower branches
   6  = highlights smaller branches
   7  = discard branches with small total distance, i.e. 10% of upper half average distance
   8  = discard branches with less than 3 nodes
   9  = plot ONLY those branches crossing the present Frame
   10 = with labels (numbers) for the tracks
   11 = all tracks in green
   12 = all tracks in red
   13 = top in red, bottom in green
   14 = top in green, bottom in red</pre><p>When positive values are used for typeOfPlot, the tracks are displayed in X,Y,T coordinates. When negative values are used for typeOfPlot, the tracks are displayed in X,Y,Z coordinates.</p><h2>frameToPlot<a name="7"></a></h2>
   
 <p>For some plotting option number 9, a specific frame can be selected, only the tracks that are present in that frame are highlighted.</p><h2>micronsPerPixel and framesPerSec<a name="8"></a></h2><p>These two parameters are used to callibrate the plots, from [pixels] to [um] and from [frames/s] to [um/s]</p>
 
 
   <pre class="codeinput">
</pre>
 
 <h2>Selected examples of plotTracks in X,Y,T<a name="9"></a></h2>
 
 <p>The first and most simple case, is plotting all the tracks in X,Y,T</p><pre class="codeinput">figure
plotTracks(handles,1);
view(20,14)
</pre>


<img  vspace="5" hspace="5" src="https://github.com/phagosight/phagosight/blob/master/figures/trackingManual7_01.png" alt=""> 

<p>This view will highlight (brown-red colours) the longest tracks against the smaller tracks (blue-cyan) and medium ones will be green-yellow. When there is a large number of tracks, it can become rather complicated to understand the plot. You can rotate the plot to find the best view, either with the mouse on the plot, or through the command view:</p><pre class="codeinput">view(-30,30)
</pre>

<img  vspace="5" hspace="5" src="https://github.com/phagosight/phagosight/blob/master/figures/trackingManual7_02.png" alt=""> <p>Options 1-6 will highlight the branches in different ways, that is, the colours assigned to them will depend on the parameter you select. In the case of option 2, a colour bar is automatically added on the right hand side. FOR ADVANCED USERS: It is possible to add a colour bar automatically for all options by uncommenting a few of the last lines on the code of plotTracks.</p><pre class="codeinput">figure
plotTracks(handles,2);
view(20,14)
</pre>




<img  vspace="5" hspace="5" src="https://github.com/phagosight/phagosight/blob/master/figures/trackingManual7_03.png" alt=""> <pre class="codeinput">figure
plotTracks(handles,3);
view(20,14)
</pre>

<img  vspace="5" hspace="5" src="https://github.com/phagosight/phagosight/blob/master/figures/trackingManual7_04.png" alt=""> <h2>Adding labels to the tracks<a name="13"></a></h2><p>Sometimes, you may be interested in knowing which track is which. Option 10 adds a text label to each track:</p><pre class="codeinput">figure
plotTracks(handles,10);
view(-41,50)
</pre>

<img  vspace="5" hspace="5" src="https://github.com/phagosight/phagosight/blob/master/figures/trackingManual7_05.png" alt=""> <h2>Large number of tracks<a name="14"></a></h2><p>Some datasets may contain a large number of tracks and then the plots with all the tracks may results a bit confusing:</p>

figure
plotTracks(handles,10);
view(-41,50)
</pre>

<img  vspace="5" hspace="5" src="https://github.com/phagosight/phagosight/blob/master/figures/trackingManual7_06.png" alt=""> <p>In those cases, there are several visualisation options that may be useful. First, it may be interesting to show all the tracks of the set, but highlight a few of them at a certain moment in time, so you know what is happening at a certain moment. For example compare the following plots with the time frames 20 and 80 selected:</p><pre class="codeinput">figure
plotTracks(handles,9,20);
view(20,14)

figure
plotTracks(handles,9,80);
view(20,14)
</pre>

<img  vspace="5" hspace="5" src="https://github.com/phagosight/phagosight/blob/master/figures/trackingManual7_07.png" alt=""> 

<img  vspace="5" hspace="5" src="https://github.com/phagosight/phagosight/blob/master/figures/trackingManual7_08.png" alt=""> <p>The second option, is to select a subset of tracks to plot just this subset (and not plot all the other ones) by passing a matrix with the tracks to plot, for instance:</p>

<pre class="codeinput">
figure
plotTracks(handles,1,[1:20]);
view(20,14)

figure
plotTracks(handles,1,[50:90]);
view(20,14)
</pre>

<img  vspace="5" hspace="5" src="https://github.com/phagosight/phagosight/blob/master/figures/trackingManual7_09.png" alt=""> 

<img  vspace="5" hspace="5" src="https://github.com/phagosight/phagosight/blob/master/figures/trackingManual7_10.png" alt=""> 

<br>
<p>
If you do not know the number of the tracks you want to plot, but instead you know some characteristics, such as the length, for instance, you can pass 
that parameter to the function. For example, if you want to plot only the tracks that exceed, say 50 hops, you can use the <b>handles.distanceNetwork.numHops</b> field
in the following way:</p>

<pre class="codeinput">
plotTracks(handles,1,find(handles.distanceNetwork.numHops>50));
</pre>
<br>

<p> Notice that you need to use <b>find</b> to properly address the matrix, if you do (handles.distanceNetwork.numHops>50) it is a logical operation where 
you ask what elements of that vector are bigger than 50, so the answer is only a yes or no, 1-0. When you use find you then get which of those elements are the ones you want.



</p>



<br>

<br>

<h2>plotting in X,Y,Z<a name="17"></a></h2><p>To display tracks in X,Y,Z you can use the same options as before, but with a negative value, that is, typeOfPlot -1 is the same as typeOfPlot 1 but in X,Y,Z, instead of X,Y,T. For example:</p><pre class="codeinput">figure
plotTracks(handles,-1);
view(20,14)
</pre>

<img  vspace="5" hspace="5" src="https://github.com/phagosight/phagosight/blob/master/figures/trackingManual7_11.png" alt=""> 


<br><br><br>
<h2>plotTrackStats<a name="18"></a></h2>
<br><br>
<p>plotTrackStats introduces several visualisation tools that may be useful while analysing datasets. Unlike plotTracks, which plots the tracks in a three-dimensional way, either in the X,Y,Z coordinate system, or the X,Y,T coordinate system, plotTrackStats displays derived measurement or statistics from the tracks and not the tracks themselves. Like plotTracks, the first input parameter to the function is the handles and the second parameter is typeOfPlot:</p>

<br><br><br>

<p>plotTrackStats(handles,typeOfPlot,currentTrack,micronsPerPixel,framesPerSec)</p>

<br><br>

<h2>typeOfPlot for plotTrackStats<a name="19"></a></h2><p>typeOfPlot is a single number that will define the way the data is displayed. The number can be between 1 and 14 and can be negative or positive. The following list explains the type of plots:</p><pre>     0  = distance per frame      single track
     1  = angle per frame         single track
     2  = distance from start     single track
     3  = angle from start        single track
     4  = cumulative distance     single track
     5  = distance per frame      all tracks
     6  = angle per frame         all tracks
     7  = distance from start     all tracks
     8  = angle from start        all tracks
     9  = cumulative distance     all tracks
     10 = av distance vs angle polar plot
     11 = Average track velocity as a angle polar plot
     11 = Total track distance as a polar plot
     12 = Maximum track velocity as a polar plot
     13 = meandering index (ratio) as a polar plot
     14 = the tracks in velocity and time as "events"</pre><h2>Single track plots<a name="21"></a></h2><p>Options 0-4 will display the characterstics of a single track in terms of the distance or angle in different ways, for example:</p>
<br>
<pre class="codeinput">
figure
plotTrackStats(handles,0,10);
</pre>


<img  vspace="5" hspace="5" src="https://github.com/phagosight/phagosight/blob/master/figures/trackingManual7_PTS_0.jpg" alt="", width="600", height="300"> 


<pre class="codeinput">
figure
plotTrackStats(handles,1,10);
</pre>


<img  vspace="5" hspace="5" src="https://github.com/phagosight/phagosight/blob/master/figures/trackingManual7_PTS_1.jpg" alt="", width="600", height="300"> 


<pre class="codeinput">
figure
plotTrackStats(handles,2,10);
</pre>


<img  vspace="5" hspace="5" src="https://github.com/phagosight/phagosight/blob/master/figures/trackingManual7_PTS_2.jpg" alt="", width="600", height="300"> 


<pre class="codeinput">
figure
plotTrackStats(handles,3,10);
</pre>


<img  vspace="5" hspace="5" src="https://github.com/phagosight/phagosight/blob/master/figures/trackingManual7_PTS_3.jpg" alt="", width="600", height="300"> 

<pre class="codeinput">
figure
plotTrackStats(handles,4,10);
</pre>


<img  vspace="5" hspace="5" src="https://github.com/phagosight/phagosight/blob/master/figures/trackingManual7_PTS_4.jpg" alt="", width="600", height="300"> 

<br>
<h2>Multiple track plots<a name="22"></a></h2>
<br>
<p>options 5-9 will display the same measurements as in 0-4 but for all the tracks of the dataset. These plots are good to analyse all the tracks at once and discover which track is the longest, or windiest, etc.</p>

<pre class="codeinput">
figure
plotTrackStats(handles,5);
</pre>


<img  vspace="5" hspace="5" src="https://github.com/phagosight/phagosight/blob/master/figures/trackingManual7_PTS_5.jpg" alt="", width="600", height="300"> 
<pre class="codeinput">
figure
plotTrackStats(handles,6);
</pre>


<img  vspace="6" hspace="5" src="https://github.com/phagosight/phagosight/blob/master/figures/trackingManual7_PTS_6.jpg" alt="", width="600", height="300"> 
<pre class="codeinput">
figure
plotTrackStats(handles,7);
</pre>


<img  vspace="7" hspace="5" src="https://github.com/phagosight/phagosight/blob/master/figures/trackingManual7_PTS_7.jpg" alt="", width="600", height="300"> 
<pre class="codeinput">
figure
plotTrackStats(handles,8);
</pre>


<img  vspace="8" hspace="5" src="https://github.com/phagosight/phagosight/blob/master/figures/trackingManual7_PTS_8.jpg" alt="", width="600", height="300"> 
<pre class="codeinput">
figure
plotTrackStats(handles,9);
</pre>


<img  vspace="9" hspace="5" src="https://github.com/phagosight/phagosight/blob/master/figures/trackingManual7_PTS_9.jpg" alt="", width="600", height="300"> 

<br>
<h2>Number of Turns<a name="33"></a></h2>
<br>
<p>You might have noticed that when the angles are plotted with options 1 and 6, the turns of the object
are calculated as the number of complete 360 degree rotations that appear. </p>
<p>For the plots of the individual tracks these are displayed as the number of turns in the title, and a marker is placed at the moment in time in which each turn appears. The markers are alternated in position 
to indicate if they turn clockwise or counter clockwise.</p>
<p>
In the multiple track plot, the number of turns are placed next to the number of the track and there is 
no differentiation between clockwise or counter clockwise. Look at these two examples:</p>

<pre class="codeinput">
figure
plotTrackStats(handles,6,1);
</pre>


<img  vspace="6" hspace="5" src="https://github.com/phagosight/phagosight/blob/master/figures/trackingManual7_PTS_1B.jpg" alt="", width="600", height="300"> 


<pre class="codeinput">
figure
plotTrackStats(handles,6);
</pre>


<img  vspace="6" hspace="5" src="https://github.com/phagosight/phagosight/blob/master/figures/trackingManual7_PTS_6B.jpg" alt="", width="600", height="300"> 


<br>
<h2>Polar plots<a name="23"></a></h2>
<br>
<p>Polar plots are good to analyse the behaviour of tracks according to the orientation of the track. Since all tracks can be seen at once, detection of outliers is extremely simple.</p>

<pre class="codeinput">
figure
plotTrackStats(handles,10);
</pre>


<img vspace="5" hspace="5" src="https://github.com/phagosight/phagosight/blob/master/figures/trackingManual7_PTS_10.jpg" alt="", width="600", height="500"> 

<pre class="codeinput">
figure
plotTrackStats(handles,11);
</pre>


<img vspace="5" hspace="5" src="https://github.com/phagosight/phagosight/blob/master/figures/trackingManual7_PTS_11.jpg" alt="", width="600", height="500"> 

<pre class="codeinput">
figure
plotTrackStats(handles,12);
</pre>


<img vspace="5" hspace="5" src="https://github.com/phagosight/phagosight/blob/master/figures/trackingManual7_PTS_12.jpg" alt="", width="600", height="500"> 

<pre class="codeinput">
figure
plotTrackStats(handles,13);
</pre>


<img vspace="5" hspace="5" src="https://github.com/phagosight/phagosight/blob/master/figures/trackingManual7_PTS_13.jpg" alt="", width="600", height="500"> 


<br>
<h2>Tracks as events<a name="24"></a></h2>
<br>
<p>A final visualisation tool will display tracks as lines with time on the x-axis and velocity on the y-axis. Each track will be displayed as a line bounded by square markers when the track begins and ends, and the position in the y-axis is given by how fast or slow the neutrophil that formed that track was. A red line shows the average velocity of the whole set for each moment in time. This plot is extremely useful to observe longitudinal changes of behaviour of the neutrophils.</p><pre class="codeinput">figure
plotTrackStats(handles,14);
</pre>

<img  vspace="5" hspace="5" src="https://github.com/phagosight/phagosight/blob/master/figures/trackingManual7_18.png" alt=""> 

<br>
