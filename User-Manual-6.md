    
<div class="content"><h1>Manual manipulation of the handles</h1><!--introduction-->
<p>At this moment, it is important to highlight that algorithms can perform many tasks, consistently and at a speed that human observers are not able to process. However, it is very hard for an algorithm to have the power of a human observer. 
              So, it may be the case that you have processed your files with the tracking algorithms, you display them and realised that maybe there are a few things that could be improved. It may be the case that there are very short tracks that do not really contribute to your analysis. 
              It may be that there are some tracks that belong to a single neutrophil, but for a variety of reasons (there was a collision between neutrophils, there was a drop in the fluorescent intensity, the neutrophil moved up or down in the z-dimension, etc.) these tracks were broken, or perhaps you simply want to observe a track and its characteristics. 
              This section introduces some tools for a user to interact manually with the tracks.</p>
          
<br>
<!--/introduction--><h2>Contents</h2>
<div><ul>
 <li><a href="#1">Manual selection of a track to display its characteristics</a></li>
 <li><a href="#4">Selecting tracks</a></li>
 <li><a href="#5">Displaying Track Information</a></li>
 <li><a href="#6">Merging two tracks into one</a></li>
 <li><a href="#7">Breaking a single track into two tracks</a></li>
 <li><a href="#8">Dealing with long and numerous tracks</a></li>                  
 <li><a href="#9">There is no UNDO!</a></li>
 </ul>
</div>
<br>
<h2>Manual selection of a track to display its characteristics<a name="1"></a></h2>
<br>
<p>The command "selectNeutrophilsM" is a utility that allows you to select an individual track, and display its basic characteristics: 
              initial and final position in X, Y, Z, T its number in the handles as well as the position of a point selected by the user.</p>
<p>To manually manipulate a track set you need to have a set with handles and a wound region previously selected, and then display 
              it with plotTracks:
</p>
<img vspace="5" hspace="5" src="https://github.com/phagosight/phagosight/blob/master/figures/trackingManual6_01.png" alt=""> 

<pre class="codeinput">load(<span class="string">'C:\Documents and Settings\Example1_mat_Ha\handles.mat'</span>)
plotTracks(handles,2);
view(6,30)
</pre>
          
    
<p>Once you have displayed the tracks, rotate them to a suitable angle of view, either with the 
              command view(angle,elevation) or using the 3D rotation that is obtained when clicking the rotate3D 
              on the main menu of the figure (red arrow). Then execute selectNeutrophilsM
</p>
<pre class="codeinput">selectNeutrophilsM(gcf,handles,woundRegion);
</pre>
<br>
<img vspace="5" hspace="5" width ="500" src="https://github.com/phagosight/phagosight/blob/master/figures/trackingManual6_02.png" alt=""> 

<img vspace="5" hspace="5" src="https://github.com/phagosight/phagosight/blob/master/figures/trackingManual6_03.png" alt=""> 

<br><br>

<h2>Selecting tracks<a name="4"></a></h2>
<br>
<p>selectNeutrophilsM will open a new window where the characteristics are displayed. 
              Initially all values will be zero, but when you move the mouse and click next to any track, 
              two dots will appear on the track, one on the initial point of the track, and one on the selected vertex of the track.
</p>
<p>Please note that selectNeutrophilsM uses the subfunction select3D (http://www.mathworks.com/matlabcentral/fileexchange/11305-springlab/content/select3d.m).
              
</p><br>
<h2>Displaying Track Information<a name="5"></a></h2>
<br>
<p>
For every track that is selected, the position together with other parameters will be displayed in the
 new window. 
	
The <b>Tortuosity</b> is calculated as the ratio of the distance of the track (that is,
              the absolute distance that the neutrophil moves at every hop between time frames) and the distance between      initial and final positions of the track. Thus a perfect straight line will have a Tortuosity of 1 and anything              else will have values greater than 1. The <b>Meandering Index</b> sometimes also called <b>Meandering Ratio</b> is the inverse of the tortuosity and has a range of [0-1].

 Look at the examples below, where tracks 5, 8, and 7 have been selected:
              
</p>
<br>
          
<img vspace="5" hspace="5"  width ="420" src="https://github.com/phagosight/phagosight/blob/master/figures/track5selected.jpg" alt=""> 

<img vspace="5" hspace="5"  width ="200" src="https://github.com/phagosight/phagosight/blob/master/figures/track5selectedA.png" alt=""> <br><br>

<img vspace="5" hspace="5"  width ="420" src="https://github.com/phagosight/phagosight/blob/master/figures/track8selected.jpg" alt=""> 

<img vspace="5" hspace="5"  width ="200" src="https://github.com/phagosight/phagosight/blob/master/figures/track8selectedA.png" alt=""> <br><br>

<img vspace="5" hspace="5"  width ="420" src="https://github.com/phagosight/phagosight/blob/master/figures/track7selected.jpg" alt=""> 

<img vspace="5" hspace="5"  width ="200" src="https://github.com/phagosight/phagosight/blob/master/figures/track7selectedA.png" alt=""> <br><br>


<p>
                This last example presents an important observation. The Tortuosity of the track is 10.67 while the track seems to be 
                straight. If we zoom into the figure, we can see that this line meanders considerably, but it is only when zoomed that it
                can be properly observed:
                
</p>
          
<pre class="codeinput">axis([60 90 91 96 1 handles.numFrames])
</pre>
<br>            
<img vspace="5" hspace="5"  width ="500" src="https://github.com/phagosight/phagosight/blob/master/figures/track7selectedzoom.jpg" alt=""> <br>
            
            

<p>You can select as many points in the figure as you like. You can then move again the figure to a suitable view angle.                 After you have rotated the figure you <b>need</b> to deselect the rotate3D icon from the figure. Once you have               selected (and taken note of track numbers, see below) just close the figure for the data and continue working.
</p>
<br>
<br>
            
<h2>Merging two tracks into one<a name="6"></a></h2><br>
<br>
<p>Perhaps you might have noted that two tracks (red and dark blue) of this figure seem to be very 
                closely positioned and the yellow track crosses in between them.
</p>    
                
 <img vspace="5" hspace="5"  width ="420" src="https://github.com/phagosight/phagosight/blob/master/figures/track7selected.jpg" alt=""> 
<p>     
                Very probably these tracks were 
                created by 2 neutrophils that collided; the yellow track was kept intact but the blue and red were 
                too far apart for the algorithms to join automatically. Once you have identified the number of the 
                tracks (4 and 8 in this case), you merge them with the following command:
</p>
            
<pre class="codeinput">handles=joinTwoTracks(handles,4,8,woundRegion);

figure
plotTracks(handles,2);
view(6,30)
</pre><img vspace="5" hspace="5" src="https://github.com/phagosight/phagosight/blob/master/figures/trackingManual6_04.png" alt=""> <br><br>

<p>There is a single track (light orange) instead of the previous ones. In the same way, it is possible to delete a track (say the 
    brown on the right hand side) with the following command:</p>
<pre class="codeinput">
handles=removeOneTrack(handles,6,woundRegion);

figure
plotTracks(handles,2);
view(6,30)
</pre>

<img vspace="5" hspace="5" src="https://github.com/phagosight/phagosight/blob/master/figures/trackingManual6_05.png" alt=""><br>
<br>

<h2>Breaking one track into two tracks<a name="7"></a></h2><br>
<p> It may be the case that errors were made at the tracking process, most probably due to neutrophil collisions where the two neutrophils
             (let's call them neutrophils A and B)
             were too close to be properly identified. This will in turn create tracks where the neutrophil jumps from neutrophil A's path into
             the path of neutrophil B. In those cases it is necessary to break the track into two separate tracks and then proceed to join the 
             tracks correctly.
</p>
<p>To break a track, you need to identify the track to be broken AND the time at which it needs to be broken, that is, the frame at which
             the error occurred. For this purpose, selectNeutrophilsM, can be used as described above. 
</p>
<img vspace="5" hspace="5" width="500" src="https://github.com/phagosight/phagosight/blob/master/figures/breakTrack1.jpg" alt=""><br>
<br>
<img vspace="5" hspace="5" width="200" src="https://github.com/phagosight/phagosight/blob/master/figures/breakTrack2A.jpg" alt=""><br>
<br>
<p> In the present example, we will break track number
             2 at time 54:
</p>
<pre class="codeinput">
handles = breakOneTrack(handles,2,54);
</pre>

<p> When we re-plot the data, we can see a shorter track and a new one where the last section of track 2 was.
</p>
<pre class="codeinput">
plotTracks(handles,2);
</pre>
<img vspace="5" hspace="5" width="500" src="https://github.com/phagosight/phagosight/blob/master/figures/breakTrack3.jpg" alt=""><br>
<br>
         
<p> At this point, it is handy to plot the tracks with their associated track numbers. Rather than using selectNeutrophilsM,
            you can use the plotting option 10 instead of 2 with plotTracks:
</p>
<pre class="codeinput">
plotTracks(handles,10);
</pre>
<img vspace="5" hspace="5" width="500" src="https://github.com/phagosight/phagosight/blob/master/figures/breakTrack4.jpg" alt=""><br>
<br>

<p> After this, you can join the tracks to correct the tracking problems:
</p>
<pre class="codeinput">
handles = joinTwoTracks(handles,2,7);
</pre>
<img vspace="5" hspace="5" width="500" src="https://github.com/phagosight/phagosight/blob/master/figures/breakTrack5.jpg" alt=""><br>
<br>
<p> And so on:
</p>
<pre class="codeinput">
handles = joinTwoTracks(handles,1,9);
handles = joinTwoTracks(handles,1,7);
handles = joinTwoTracks(handles,1,7);
</pre>
<img vspace="5" hspace="5" width="500" src="https://github.com/phagosight/phagosight/blob/master/figures/breakTrack6.jpg" alt=""><br>
<br>

<p>Notice how the track numbers go changing with every procedure, so when tracks 1 and 7 were joined, the one that was called 8 becomes 7 and then can
    be joined to the merger of 1 and 7 which was called 1.</p>
<br>
<br>
<br>

<h2>Dealing with long and numerous tracks  <a name="8"> </a></h2>
<br>

<p>In some cases, PhagoSight may generate a large amount of tracks, which span a considerable number of time points. In those cases, visualisation may become a complex and sometimes confusing process. There are several ways to deal with cases like these ones. Take for instance the image below, it contains  168 tracks that span 1,800 time points.
</p><br />             
<img vspace="5" hspace="5" width="500" src="https://github.com/phagosight/phagosight/blob/master/figures/manyLongTracks_1.jpg" alt=""><br>
<p>
The first technique that can help the visualistion of these tracks is to reduce the field of view, by zooming in with the command 'view' like this:
</p><br />

<pre class="codeinput">
axis([100 900 100 800 1 400])
</pre>
<img vspace="5" hspace="5" width="500" src="https://github.com/phagosight/phagosight/blob/master/figures/manyLongTracks_2.jpg" alt=""><br>


<p> With the current field of view it is easier to distinguish the tracks individually. If necessary we can repeat as many times as required:

</p><br />

<pre class="codeinput">
axis([100 900 100 800 200 400])
</pre>
<img vspace="5" hspace="5" width="500" src="https://github.com/phagosight/phagosight/blob/master/figures/manyLongTracks_3.jpg" alt=""><br>

<p> At this moment we can call selectNeutrophilsM as previously and join/break/delete tracks. However, it is pretty evident than finding pairs between a large number of tracks can be considerably time consuming. To join a large number of tracks with one single instruction you can use 'joinMultipleTracks' in the following way:

</p><br />


<pre class="codeinput">
handles     = joinMultipleTracks(handles);  
</pre>

<p> joinMultipleTracks looks for pairs of tracks that could be linked together by measuring the distance between the end of one track and the beginning of the other and at the same time looks for other candidate tracks that could be close by. Several selection criteria are employed to determined a distance beyond which two tracks cannot be linked, a minimum distance at which two possible candidates can be compared and one selected, etc. This function then calls joinTwoTracks for each pair of candidate Tracks. It can link many tracks in one go, in the previous example it can join more than 100. You can call this function several times as once two tracks have been linked, it is possible that others can be considered. If we look at the results with the previous example, we can see that fewer tracks (27) are present now.
</p><br />

<img vspace="5" hspace="5" width="500" src="https://github.com/phagosight/phagosight/blob/master/figures/manyLongTracks_4.jpg" alt=""><br>

<p> Again we can reduce the field of view to compare with our previous case
</p><br />

<pre class="codeinput">
axis([100 900 100 800 200 400])
</pre>

<img vspace="5" hspace="5" width="500" src="https://github.com/phagosight/phagosight/blob/master/figures/manyLongTracks_5.jpg" alt=""><br>



<p>
</p><br />

<h2><b>There is no UNDO!</b><a name="9"></a></h2><br>
<br>
 

<p>All these changes are stored in the variable "handles", and once you delete a track or join two, the previous configuration is lost, i.e. THERE IS NO UNDO! So, it may be a good idea to keep the tracks in a separate variable just in case you do want to "undo" something so <b>before</b> you start doing any changes, store the handles in a different variable, for instance:</p>
<pre class="codeinput">handlesPreManualLink = handles;
</pre>
<br>
<p>Then, do all the changes, and finally, save the two variables (and any other you want) into the new final handles file:</p>
<br>
<pre class="codeinput">save (<span class="string">'handlesNew.mat'</span>,<span class="string">'handles'</span>,<span class="string">'handlesPreManualLink'</span>,<span class="string">'woundRegion'</span>);
</pre>
<br>