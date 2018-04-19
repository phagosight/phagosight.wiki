# Tracking Neutrophils with PhagoSight: 5

<h2>Contents</h2><div>
<ul>
<li><a href="#1">Plotting the tracks overlaid on a slice of DIC</a></li>
<li><a href="#9">Plotting the Activation Points of the tracks</a></li>
<li><a href="#8">Plotting the Wound Region on the DIC</a></li>                 
                  
                  
</ul></div>
<h2>Plotting the tracks overlaid on a slice of DIC<a name="1"></a></h2>
<p>
              To generate an image with one slice of the fish from the DIC and the
              tracks "going up" you will need to have the data of the handles to
              generate the tracks and you also need one slice of the DIC, which will be
              in the dataR files. So yonu need to either load the data or drag and drop at the command line:
</p>
<pre class="codeinput">
load(<span class="string">'finalHandles.mat'</span>);
load(<span class="string">'T00001.mat'</span>);
</pre>
<p>Once you have the data, plot the tracks in any of the options that you have, for instance to highlight the fastest tracks, using option "2" in the third parameter:</p>
<img vspace="5" hspace="5" src="https://github.com/phagosight/phagosight/blob/master/figures/trackingManual5_01.png" alt=""> 
          
<pre class="codeinput">
hplotTracks       = plotTracks(handles,2, handles.distanceNetwork.numHops&gt;35);
</pre>
          
          
<p>Then, we need to draw the DIC image at the bottom of te tracks, that is of course if you have loaded the image of the first time point, if you loaded a different dataR time point you need to modify ZZ by multiplying by the appropriate time (i.e. T00099 --&gt; 99*ones). Meshgrid creates a uniformly spread grid that will be used for the plot of the DIC</p>
<pre class="codeinput">[XX,YY]                     = meshgrid((1:handles.cols),(1:handles.rows));
ZZ                          = 1 * ones(handles.rows,handles.cols);
</pre>
<p>Then select the slice of the DIC you want to plot (in this case it is 6) and use "surf":</p>
<pre class="codeinput">surf(XX,YY,ZZ,dataR(:,:,6),<span class="string">'edgecolor'</span>,<span class="string">'none'</span>)
</pre><img vspace="5" hspace="5" src="https://github.com/phagosight/phagosight/blob/master/figures/trackingManual5_02.png" alt=""> 
<p>Finally adjust the axis, the colormap and the view:</p><pre class="codeinput">axis([1 handles.cols 1 handles.rows 1 handles.numFrames])
colormap(gray)
view(40,30)
colorbar(<span class="string">'off'</span>)
</pre><img vspace="5" hspace="5" src="https://github.com/phagosight/phagosight/blob/master/figures/trackingManual5_03.png" alt=""> <p>If the DIC comes too dark or bright you can modify this with the colormap, either directly like this</p><pre class="codeinput">colormap(gray.^(1/2))
colormap(gray.^2)
</pre>
<img vspace="5" hspace="5" src="https://github.com/phagosight/phagosight/blob/master/figures/trackingManual5_04.png" alt=""> <p>or using</p>

<pre class="codeinput">colormapeditor
</pre><p>which allows you to manipulate the levels with a graphical user interface.</p>

<br/>
<h2>Plotting the activation points of a track<a name="9"></a></h2>
<br>
<p>Sometimes it is interesting to see the points where the tracks start moving towards the wound with a certain constant speed.
              That is, the neutrophils may be stationary in one point, and at a certain moment they become activated and start moving.
              By analysing the slope of the track we can determine the moment when this activity begins, and also we can indicate where 
              is the artificial boundary of the wound set.
</p>
<p>To do this, type:</p>

<pre class="codeinput">displayActivationPoint(handles);
</pre>
          
          
<p>or if you have the DIC in the dataR matrix:</p>
<pre class="codeinput">displayActivationPoint(handles,dataR);
</pre>
<p>
This function requires that you have calculated the activation points previously (with effectiveDistance and effectiveTracks), and to do that you need the manually-labelled woundRegion. If you have not calculated that previously, you can pass woundRegion as an argument to the function:
</p>       
<pre class="codeinput">displayActivationPoint(handles,dataR,woundRegion);
</pre>       
          
<img vspace="5" hspace="5" width ="600 " src="https://github.com/phagosight/phagosight/blob/master/figures/trackingManual5_05.jpg" alt=""> <p>The circles indicate the activation point and the stars the wound boundary.</p>

<br>
<h2>Plotting the Wound Region on the DIC<a name="8"></a></h2>

<br> 
<p>In some cases it is useful to overlay the manually-drawn wound region on the DIC data. This can be done in several ways, but one of the easiest is to create a new variable where the DIC and the wound region are combined.</p><!--/introduction--><p>To begin, you need to have two separate matrices: dataR (or dataIn) with the DIC, and woundRegion with the wound. The DIC may be stored as one or more slices within dataR so you need to select the correct slice of the matrix, in this case, the first one (:,:,1):</p><pre class="codeinput">figure(1)
subplot(121); imagesc (dataR(:,:,1));
subplot(122); imagesc (woundRegion);
</pre>

<img vspace="5" hspace="1" src="https://github.com/phagosight/phagosight/blob/master/figures/AddWoundToDIC_01.png" width="620px" alt=""> 

<p>If you do not have the wound region defined, you can draw it manually with</p><pre class="codeinput">woundRegion                                 = roipoly();
</pre><p>as it was described previously.</p>

<p>Next you need to combine both matrices into a new matrix, say dataR_WR, that will combine them.</p><pre class="codeinput">figure(2)
dataR_WR = dataR(:,:,1).*(1-zerocross(woundRegion));
imagesc(dataR_WR)
colormap(gray)
</pre>

<img vspace="5" hspace="1" src="https://github.com/phagosight/phagosight/blob/master/figures/AddWoundToDIC_02.png" alt=""> 

<p>If the line is to thin, it may seem not to be present, depending on the size of the plot. In those cases, you can dilate it to an adequate thickness with the command <i>imdilate</i>:</p><pre class="codeinput">dataR_WR = dataR(:,:,1).*(1-imdilate(zerocross(woundRegion),ones(3)));
imagesc(dataR_WR)
colormap(gray)
</pre>

<img vspace="5" hspace="1" src="https://github.com/phagosight/phagosight/blob/master/figures/AddWoundToDIC_03.png" alt="">
<br>
<br>


