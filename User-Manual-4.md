<h1>Tracking Neutrophils with PhagoSight: 4</h1>
<h2>Contents</h2>
<div>
<ul>
<li><a href="#7">Exploring Stats a bit further</a></li>
<li><a href="#1">Tracks characteristics as "maps"</a></li>
<li><a href="#8">Intensity image and maps combined</a></li>
</ul>
</div>
         
         
         
 
<h2>Exploring Stats a bit further<a name="9"></a></h2>
 

<p> There are some metrics that depend on the wound region, in particular the size of the wound region
    can alter the time at which a neutrophil arrives, or the quantity that arrive. There are some other metrics
    that do not depend on this manually delineated region </p>
<p>For the following metrics, when a neutrophil is moving towards the wound area is considered
            to be in <i>translation</i>, and when it has reached the wound, it is considered to be in <i>exploration</i></p>


<br>
<h2>     Metrics</h2>
<ul>
<li>1 absolute number of Neutrophils in Exploration</li>
<li>2 relative number of Neutrophils in Exploration</li>
<li>3 forwardRatio Total</li>
<li>4 forwardRatio Exp</li>
<li>5 forwardRatio Trans</li>
<li>6 inExplorationRatio</li>
<li>7 inWoundRatio Tot</li>
<li>8 IdleWoundRatio</li>
<li>9 backwardRatioTot</li>
<li>10 LeaveWoundRatio</li>
<li>11 LeaveWoundRatio2</li>
<li>12 LeaveWoundRatio3</li>
<li>13 staticRatio</li>
<li>14 returnRatio</li>
<li>15 returnRatio2</li>
</ul>

<p>To calculate these metrics, for all movements of cells between frames, the orientation 
    (angle) was calculated and a histogram revealed two main orientations, one that 
    corresponded *towards* the wound, and another opposite. For every hop, the distance 
    and angle were calculated:</p>

<ul>
<li>absDistPerHop Absolute distance per hop</li>
<li>anglePerHop angle per hop</li>
<li>avDisHop average of all hops</li>
</ul>

<p>Using the peak of towards, the X,Y coordinates were rotated so that the wound 
    was on the right and X dimension indicated movement to/from wound and Y indicated 
    lateral movements. From this rotated coordinate system we get several measurements:
</p>

<ul>
<li>       maxDispl maximum displacement towards the wound (extreme X)</li>
<li>oriDistPerHop oriented distance per hop, projection to X axis, 
        which is always lower or equal to the absolute distance and may change direction
</li>
<li>latDistPerHop lateral distance per hop, projection to Y axis</li>    
<li>
        furthestPoint 0 for all points BEFORE cell reaches maxDispl, 1 afterwards
</li>
<li>furthestPoint2 1 for all points that are within n*average Hop from maxDispl, 
        0 otherwise</li>
<li>effDistPerHop Effective distance per hop = oriented distance / absolute distance, 
        will vary between [-1,+1].</li>
</ul>


<p>We also need a record if the cell is inside or outside the wound (inWound), 1 inside, 
    0 outside and changes as the cell moves inside or outside and another variable that 
    records just if the cell reached the wound (networkReachWound) 0 before the cell reaches 
    the wound and 1 afterwards.
</p>


<p>With those metrics, we then calculate for every track, the measurements that summarise the behaviour:
</p>

<ul>
<li>3 forwardRatioTot= sum(effDistPerHop>0.6)./numHops;
</li> <li> 4 forwardRatioE = sum((inWound.*effDistPerHop)>0.6)./ numHopsExploration;
</li> <li> 5 forwardRatioT = sum(((posFinalNetwork-networkReachWound).*effDistPerHop)>0.6)./numHopsTranslation;
</li> <li> 6 inExplorationRatio = numHopsInWound./ numHops;
</li> <li> 7 inWoundRatio= numHopsInWound./ numHopsExploration;
</li> <li> 8 IdleWoundRatio = sum(inWound.*(absDistPerHop<0.7))./numHopsInWound;
</li> <li> 9 backwardRatioTot = sum(oriDistPerHop<-0.6)./ numHops;
</li> <li> 10 LeaveWoundRatio= sum(networkReachWound.*(oriDistPerHop<-1) ) ./ numHopsExploration;
</li> <li> 11 LeaveWoundRatio2 = sum(networkReachWound.*(effDistPerHop<-0) ) ./ numHopsExploration;
</li> <li> 12 LeaveWoundRatio3 = sum(networkReachWound.*(oriDistPerHop<-1) ) ./ sum(networkReachWound.*(absDistPerHop>1) );
</li> <li> 13 staticRatio = (sum(furthestPoint2)-1) ./ numHops;
</li> <li> 14 returnRatio = sum(furthestPoint.*(oriDistPerHop<0) ) ./ sum(furthestPoint);
</li> <li> 15 returnRatio2= sum(furthestPoint.*(oriDistPerHop<-(3.5*avDisHop)) ) ./ sum(furthestPoint);
</li> <li> 17 average of absolute velocity per track
</li> <li> 18 average of absolute velocity per track in Exploration
</li> <li> 19 average of absolute velocity per track in Translation
</li> <li> 20 average of oriented velocity per Track
</li> <li> 21 average of oriented velocity per Track in Exploration
</li> <li> 22 average of oriented velocity per Track in Translation
</li> <li> 23 average of lateral velocity per Track
</li> <li> 24 average of lateral velocity per Track in Exploration
</li> <li> 25 average of lateral velocity per Track in Translation
</li> <li> 26 how many tracks enter the wound and leave
</li> <li> 27 how many tracks enter the wound and leave / total number of tracks
</li>
    
</ul>



<p>To access these metrics (from where you can copy to excel if needed!) you need to open the handles by
double clicking on that variable on the workspace:</p>

<br>
<br>
<img vspace="5" hspace="5" width =" 600" src="https://github.com/phagosight/phagosight/blob/master/figures/handles1.png">
<br>
<br>
<br>
<br>
<img vspace="5" hspace="5" src="https://github.com/phagosight/phagosight/blob/master/figures/handles2.png">
<br>
<br>

<p>Then you can either read the values stored there (rows and columns of the data, for instance), or
    double click on the fields of interest. In this case we are interested on handles.distMaps and handles.distanceNetwork:</p>


<br>
<br>
<img vspace="5" hspace="5" src="https://github.com/phagosight/phagosight/blob/master/figures/handles3.png">
<br>
<br>
<br>
<br>
<img vspace="5" hspace="5" src="https://github.com/phagosight/phagosight/blob/master/figures/handles4.png">
<br>
<br>

<p>The fields there will contain either:</p>
<ul>
<li> (a) the average value for the field, </li>
<li> (b) an average value for the track, in these cases you will  see that the
        value is something like <1 x 222 double>, that is, there were 222 tracks registered
        and there is one double value for each of them, or</li>
<li>(c) there are values for each hop of a neutrophil along the movement in the fish. In these
        cases, you have something like <324 x 222 double>. This means that the longest track was 324 hops,
        and there were 222 tracks and for each hop and every track there is a value. Since no all tracks will
        be equally long, the rest of the column for each track will be filled with zeros.</li>
</ul>
   
<p>    If there is a metric for which a certain track does not qualify (for instance, it did not reach the wound
    and the metric is related to the neutrophil reaching the wound) it will have a value of NaN (not a number). These are to
    be ignored. Look at the following examples:
    
</p>  
        
<br>
<br>
<img vspace="5" hspace="5" src="https://github.com/phagosight/phagosight/blob/master/figures/handles6.png">
<br>
<br>

<br>
<br>
<img vspace="5" hspace="5" src="https://github.com/phagosight/phagosight/blob/master/figures/handles7.png">
<br>
<br>
<br>
<br>
<img vspace="5" hspace="5" src="https://github.com/phagosight/phagosight/blob/master/figures/handles8.png">
<br>
<br>
        
         
         
                          
         
<h2>Tracks characteristics as "maps"<a name="1"></a></h2>

         
         
<p>A different way to visualise the data is through "maps" in which the data calculated per region and (if the suitable data
            is available) overlaid on the data. These maps require more fields that are generated if the "wound" can be determined. The
            wound allows the calculation of the distance projected towards the line of direct distance, that is the oriented distance,
            or the perpendicular movement, the lateral distance.
</p><pre class="codeinput">load <span class="string">NeutropTest_mat_Re/T00001.mat</span>

imagesc(dataR(:,:,8))
woundRegion                                 = roipoly();
</pre>
<img vspace="5" hspace="5" src="https://github.com/phagosight/phagosight/blob/master/figures/trackingManual4_01.png"> 
<p>roipoly selects a region of interest (roi) with a polygon. With the mouse one can select the region by clicking points, and
            a double-click finishes the selection.



<br>
<img vspace="5" hspace="5" src="https://github.com/phagosight/phagosight/blob/master/figures/Figure12.png"> 
<br><br>


 Once this wound region has been selected it is passed as a variable to the following
            functions
</p><pre class="codeinput">handles       = effectiveDistance(handles,woundRegion);

disp (handles)
</pre>
<pre class="codeoutput">             numFrames: 9
                  rows: 250
                  cols: 250
                  levs: 24
               minBlob: 10
            thresLevel: [2.1054e+03 3.1856e+03]
           nodeNetwork: [132x31 double]
          neighNetwork: [9x15 double]
        reducedNetwork: [9x15 double]
         linkedNetwork: [9x15 double]
          finalNetwork: [9x15 double]
       distanceNetwork: [1x1 struct]
            finalLabel: [1 2 3 4 5 6 7 8 9 10 11 12 13 14 15]
    explorationNetwork: [9x15 double]
    translationNetwork: [9x15 double]
        inWoundNetwork: [9x15 logical]

</pre>
             
<br></br>
<p>To understand better the differences between the absolute, lateral and oriented velocities, it is
             useful to think of the images as a Cartesian plane, where one of the axis is determined by the
             orientation of the wound that has been previously selected, and the other axis, perpendicular to the wound
             should be parallel to the body of the fish as shown in the figure below.
             
</p>
<p>
                 Once this orientation has been determined, the movement of the neutrophils is described
                 in terms of the movement <b>towards</b> the wound, that is the <b>oriented movement</b>
                 and the movement <b>parallel</b> to the wound, the <b>lateral movement</b>. Together these two
                 components will form a total or <b>absolute movement</b>. From these movements the corresponding 
                 velocities are derived. In the example below, the first hop in a series of displacements of a Neutrophil
                 has a larger oriented than lateral component. In the second hop, the movement is almost completely oriented 
                 towards the wound. The third hop moves away from the wound with a negative oriented velocity and a large
                 lateral velocity.
                 
</p>
 <br>
<img vspace="5" hspace="5" width ="600" src="https://github.com/phagosight/phagosight/blob/master/figures/Figure13.png"> 
<br><br>            
             
 <p>
     The calculation of effectiveDistance adds <b>handles.translationNetwork</b> (those movements before the neutrophil reaches the wound),
<b>handles.explorationNetwork</b> (those movements after the neutrophil reaches the wound) and <b>handles.inWoundNetwork</b> (a register
    if the neutrophil is inside or outside the wound). The following fields are created in <b>handles.distanceNetwork</b>:
</p>
<pre class="codeinput">
<span class="comment">
% numHopsTranslation,       = number of hops in Translation / 
% numHopsExploration        = number of hops in Exploration 
% perHopT, perHopE,         = distance of each hop in Translation / Exploration        
% perHopOrientedT,          = oriented distance in Translation
% perHopEffectiveT,         = effective distance in Translation
% perHopOrientedE,          = oriented distance in Exploration
% perHopEffectiveE,         = effective distance in Exploration
% forwardRatioE,            = Forward ratio in Exploration
% forwardRatioT,            = Forward ratio in Translation
% forwardRatioTot,          = Forward ratio in Total

</pre>
        
<br></br>
<p>To calculate the maps, use:</p>
<pre class="codeinput">handles      = effectiveTracks(handles,woundRegion);

disp (handles)
</pre><pre class="codeoutput">Warning: Divide by zero.
Warning: Divide by zero.
Warning: Divide by zero.
Warning: Divide by zero.
Warning: Divide by zero.
Warning: Divide by zero.
Warning: Divide by zero.
Warning: Divide by zero.
Warning: Divide by zero.
Warning: Divide by zero.
Warning: Divide by zero.
Warning: Divide by zero.
Warning: Divide by zero.
Warning: Divide by zero.
             numFrames: 9
                  rows: 250
                  cols: 250
                  levs: 24
               minBlob: 10
            thresLevel: [2.1054e+03 3.1856e+03]
           nodeNetwork: [132x31 double]
          neighNetwork: [9x15 double]
        reducedNetwork: [9x15 double]
         linkedNetwork: [9x15 double]
          finalNetwork: [9x15 double]
       distanceNetwork: [1x1 struct]
            finalLabel: [1 2 3 4 5 6 7 8 9 10 11 12 13 14 15]
    explorationNetwork: [9x15 double]
    translationNetwork: [9x15 double]
        inWoundNetwork: [9x15 logical]
               inWound: [9x15 double]
              distMaps: [1x1 struct]

</pre><p>Do not worry about the warnings, these indicate that in some cases there are not enough data to calculate a division. The maps are inside handles.distMaps</p><pre class="codeinput">disp (handles.distMaps)
</pre><pre class="codeoutput">     absDistPerHop: [9x15 double]
       anglePerHop: [9x15 double]
     oriDistPerHop: [9x15 double]
     furthestPoint: [9x15 double]
    furthestPoint2: [9x15 double]
     latDistPerHop: [9x15 double]
     effDistPerHop: [9x15 double]
       nodeNetwork: [132x37 double]
        absDistMap: [250x250 double]
        oriDistMap: [250x250 double]
          angleMap: [250x250 double]
        latDistMap: [250x250 double]
        effDistMap: [250x250 double]

</pre><p>The maps can be visualised with the command "mesh":</p><pre class="codeinput">mesh(handles.distMaps.oriDistMap)
</pre><img vspace="5" hspace="5" src="https://github.com/phagosight/phagosight/blob/master/figures/trackingManual4_02.png"> <p>For this example, since there are not many time frames, the result does not look very revealing, but here are other examples:</p>
<h2>Intensity image and maps combined.<a name="8"></a></h2>
<p>Finally, if you want to display the maps combined with the intensity images of the data, you can follow this code to place
            the map slightly below the image (good when the map has only positive values)
</p><pre class="codeinput">load <span class="string">NeutropTest_mat_Re/T00001.mat</span>

[rowsP,colsP,levsP]   = size(dataR);
meshdataR       = zeros(rowsP,colsP);
[RR,CC]         = meshgrid(1:colsP,1:rowsP);

dataToSurf=dataR(:,:,6);
dataToSurf=dataToSurf-min(dataToSurf(:));

stepMeshMap=1;
stepMesh=6;

dataToMesh = handles.distMaps.absDistMap;

hold <span class="string">off</span>
surf(RR(1:stepMeshMap:end,1:stepMeshMap:end),CC(1:stepMeshMap:end,1:stepMeshMap:end),min(dataToMesh(:))+0.01+meshdataR(1:stepMeshMap:end,1:stepMeshMap:end), dataToSurf(1:stepMeshMap:end,1:stepMeshMap:end,1),<span class="string">'edgecolor'</span>,<span class="string">'interp'</span>)
hold <span class="string">on</span>

mesh(RR(1:stepMesh:end,1:stepMesh:end),CC(1:stepMesh:end,1:stepMesh:end),dataToMesh(1:stepMesh:end,1:stepMesh:end),<span class="string">'marker'</span>,<span class="string">'none'</span>,<span class="string">'LineStyle'</span>,<span class="string">'-'</span>,<span class="string">'facecolor'</span>,<span class="string">'none'</span>,<span class="string">'edgecolor'</span>,<span class="string">'b'</span>)
axis <span class="string">tight</span>
axis <span class="string">ij</span>
rotate3d <span class="string">on</span>
view(45,40)
title(<span class="string">'Absolute velocity'</span>)
</pre><img vspace="5" hspace="5" src="https://github.com/phagosight/phagosight/blob/master/figures/trackingManual4_03.png"> <p>Or to place the map above the image (good when the map has negative values)  use this:</p><pre class="codeinput">dataToMesh = handles.distMaps.oriDistMap;

hold <span class="string">off</span>
surf(RR(1:stepMeshMap:end,1:stepMeshMap:end),CC(1:stepMeshMap:end,1:stepMeshMap:end),min(dataToMesh(:))+0.01+meshdataR(1:stepMeshMap:end,1:stepMeshMap:end), dataToSurf(1:stepMeshMap:end,1:stepMeshMap:end,1),<span class="string">'edgecolor'</span>,<span class="string">'interp'</span>)
hold <span class="string">on</span>
mesh(RR(1:stepMesh:end,1:stepMesh:end),CC(1:stepMesh:end,1:stepMesh:end),dataToMesh(1:stepMesh:end,1:stepMesh:end),<span class="string">'marker'</span>,<span class="string">'none'</span>,<span class="string">'LineStyle'</span>,<span class="string">'-'</span>,<span class="string">'facecolor'</span>,<span class="string">'none'</span>,<span class="string">'edgecolor'</span>,<span class="string">'b'</span>)
axis <span class="string">tight</span>
axis <span class="string">ij</span>
rotate3d <span class="string">on</span>
view(45,40)
title(<span class="string">'Effective velocity'</span>)
</pre><img vspace="5" hspace="5" src="https://github.com/phagosight/phagosight/blob/master/figures/trackingManual4_04.png"> 



