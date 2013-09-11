<html>
<body>

<h3>Build sr-ronex with catkin</h3>
<p>
 <ol>
  <li>to get sr-ronex git clone there and checkout R_hydro branch e.g.<br>
   <code>git clone https://github.com/shadow-robot/sr-ronex-dev.git sr_ronex_ws</code><br>
   <code>git checkout R_hydro</code></li>
  <li>switch to the workspace directory sr_ronex_ws and ran<br>
   <code>catkin_make</code></li>
  <li>download and install dependencies<br>
   <code>sudo apt-get install ros-hydro-desktop-full</code><br>
   <code>sudo apt-get install ros-hydro-pr2-controller-interface</code><br>
   <code>sudo apt-get install ros-hydro-pr2-ethercat-drivers</code><br>
   <code>sudo apt-get install ros-hydro-pr2-hardware-interface</code><br>
   <code>sudo apt-get install ros-hydro-pr2-common</code><br></li>
 </ol>
</p>

<h3>Run Tests</h3>
<p>
 <ol>
  <li>switch to the build subfolder of the workspace folder and ran make tests e.g.<br>
   <code>cd sr_ronex_ws/build</code><br>
   <code>make tests</code></li>
  <li>then ran make test to actually run the tests<br>
   <code>make test</code></li>
 </ol>
<p>

</html>
</body>