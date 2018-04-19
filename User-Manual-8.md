<h1>Tracking Neutrophils with PhagoSight: 8</h1>
<h2>Contents</h2>
<div>
<ul>

<li><a href="#9">Videos of the tracking process</a></li>
<li><a href="#8">Display options</a></li>
<li><a href="#7">Displaying only a subset of the tracks  </a></li>
</ul>
</div>
<br></br>
<br></br>
<h2>Videos of the tracking process<a name="9"></a></h2>
<p>
             The ultimate visualisation technique is to watch the neutrophils moving about and the tracks displayed next to them!
</p>
<p>In some cases it is useful to generate a video of the datasets that have been tracked.
 It will show you the segmented neutrophils and a series of lines that represent the tracks, from the starting to the end of the track. The colours of the tracks are related to the velocity of each track, blue corresponds to slowest ones, red and brown to the fastest ones and yellow-green to intermediate ones. To generate the videos you need to use the <b> plotNeutrophilMovie</b>. You can call the function without input or output arguments:
</p>
<pre class="codeinput">
   plotNeutrophilMovie();
</pre>

<p> The code will open a window to find the correct folder where the handles are stored, or conversely, you can directly pass the folder name:
</p>

<pre class="codeinput">
   F = plotNeutrophilMovie(<span class="string">'NeutropTest_mat_Ha'</span>);
</pre>

<p> This command will read the handles and the reduced data or the labelled data to produce each frame of the video. The video  will be automatically save in a new folder with the extension <b>_mat_VI</b>, one video will be saved as an uncompressed  "AVI" movie file, and a second will be saved as an animaged "GIF". The movie in matlab format is passed to the variable "F" in case you need to manipulate the data further or you want to save it with a different name or in a different location.</p>


<img vspace="5" hspace="5" src="https://github.com/phagosight/phagosight/blob/master/figures/NeutropTest_mat_Lab_S.gif">

<br>

<p>  This particular video has only 9 frames, so it does not look particularly good, here is an example with more frames:</p>


<br>
<br>


<img vspace="5" hspace="5" src="https://github.com/phagosight/phagosight/blob/master/figures/videoExample.gif">

<br></br>
<br></br>
<br>
<h2>Display options<a name="8"></a></h2>
         

<br>
<p>
<b> plotNeutrophilMovie</b> has several different options to generate the movies. First, you can select if you 
want to display the intensity of the neutrophils or the segmented neutrophils. For the intensity, there are 2 options, one
displays the neutrophils in green/red colour over a black background, and the other displays them in MATLAB's "jet" colourmap 
(dark blue - cyan - green - yellow - orange - red - brown, from low to high intensities). You can also select if you want to 
 display a slice of DIC and the tracks and neutrophils overlaid on it. There are 7 combinations in total:        
</p>
<ol>
<li> Neutrophil intensity in green/red   plus tracks</li>
<li> Neutrophil intensity in green/red plus a slice of DIC   plus tracks</li>
<li> Neutrophil intensity in JET   plus tracks</li>
<li> Neutrophil intensity in JET plus a slice of DIC   plus tracks</li>
<li> Neutrophil Labels in JET   plus tracks</li>
<li> Neutrophil Labels in JET plus a slice of DIC   plus tracks</li>        
<li> Neutrophil intensity in green/red   without tracks</li>
<li> Neutrophil intensity in green/red plus a slice of DIC  without tracks</li>
</ol>
<p>Of course, you need to have DIC to be able to use the options 2, 4,and 6. To select any of the previous options, you have to
    use a second argument when you call plotNeutrophil movie.  <b> plotNeutrophilMovie</b> detects the green/red colours of the neutrophils plus the presence of DIC as described by the field handles.ChannelDistribution, so you do not need to do anything in particular to get the green/red colours.</p>
    
 <p>The difference are shown in  the following examples where the first frame of the sequence is displayed:</p>
    
  <pre class="codeinput">  
[F1]=plotNeutrophilMovie ('Example1_mat_Ha',1);
  </pre>

<img vspace="5" hspace="5" width ="400" src="https://github.com/phagosight/phagosight/blob/master/figures/plotMovie_op1.jpg">
<br></br>   
    
<pre class="codeinput">
[F2]=plotNeutrophilMovie ('Example1_mat_Ha',2);
</pre>
    
  <img vspace="5" hspace="5" width ="400" src="https://github.com/phagosight/phagosight/blob/master/figures/plotMovie_op2.jpg">
<br></br>   
      
<pre class="codeinput">
[F3]=plotNeutrophilMovie ('Example1_mat_Ha',3);
</pre>
    
<img vspace="5" hspace="5" width ="400" src="https://github.com/phagosight/phagosight/blob/master/figures/plotMovie_op3.jpg">
<br></br>   
     
<pre class="codeinput">
[F4]=plotNeutrophilMovie ('Example1_mat_Ha',4);
</pre>
    
<img vspace="5" hspace="5" width ="400" src="https://github.com/phagosight/phagosight/blob/master/figures/plotMovie_op4.jpg">
<br></br>   
    
<pre class="codeinput">
[F5]=plotNeutrophilMovie ('Example1_mat_Ha',5);
</pre>
    
<img vspace="5" hspace="5" width ="400" src="https://github.com/phagosight/phagosight/blob/master/figures/plotMovie_op5.jpg">
<br></br>   
    
<pre class="codeinput">
[F6]=plotNeutrophilMovie ('Example1_mat_Ha',6);
</pre>

<img vspace="5" hspace="5" width ="400" src="https://github.com/phagosight/phagosight/blob/master/figures/plotMovie_op6.jpg">
<br></br>   
    
    
    
    
    
<pre class="codeinput">
[F6]=plotNeutrophilMovie ('Example2_mat_Ha',3);
</pre>

<img vspace="5" hspace="5" width ="400" src="https://github.com/phagosight/phagosight/blob/master/figures/plotMovie_op7.jpg">
<br></br>  



<pre class="codeinput">
[F6]=plotNeutrophilMovie ('Example3_mat_Ha',7);
</pre>

<img vspace="5" hspace="5" width ="400" src="https://github.com/phagosight/phagosight/blob/master/figures/video_2.gif">
<br></br>  
<br></br>


<h2>Displaying only a subset of the tracks<a name="7"></a></h2>
         
<p> In some cases, especially when you have a large number of tracks to display, it may be useful to display only a subset of the tracks. 
<b> plotNeutrophilMovie</b> accepts a third input parameter that allows the function to select a few tracks only.
    This option may be interesting if you want to analyse just a few neutrophils and their behaviour. 
    For instance, you may be interested in the tracks of two neutrophils, say 1 and 3, so you can pass the following parameters:
</p>


<pre class="codeinput">
[F6]=plotNeutrophilMovie ('Example2_mat_Ha',5,[1 3]);
</pre>

<img vspace="5" hspace="5" width ="400" src="https://github.com/phagosight/phagosight/blob/master/figures/plotMovie_op8.jpg">
<br></br>  

<p> Compare that with one of the previous examples, we only selected two tracks from the subset. When you do not know which track is which, you can address the handles (see Advanced Matrix Manipulation in the Introduction and handles structure) to select a subset with particular characteristics, for instance you may be interested in displaying only those tracks that span more than a certain number of time frames. In a case like that the third parameter is extracted from  <b>handles.distanceNetwork.numHops</b> and the length you desire:

<pre class="codeinput">
[F6]=plotNeutrophilMovie ('Example2_mat_Ha',1, find(handles.distanceNetwork.numHops>10));
</pre>
<br></br>  

<p>The previous line of code would select only those tracks that have more than 10 hops. Notice that you need to use <i>find</i> to address the matrix correctly.</p>
<br>




<p>Finally, If you do not know the folder where your data is located, you can call the function without any parameters and a
window will open allowing you to browse through your files to locate the folder you want.</p>   
        
<p></p>

  