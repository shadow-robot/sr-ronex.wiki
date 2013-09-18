<html>
<body>

<h3>Build sr-ronex with catkin</h3>
<p>
 <ol>
  <li>make a workspace directory<br><code>mkdir -p sr_ronex_ws/src</code>
  <li>to get sr-ronex git clone in an src sub-folder and checkout development branch e.g.<br>
   <code>cd sr_ronex_ws/src</code><br>
   <code>git clone https://github.com/shadow-robot/sr-ronex-dev.git</code><br>
   <code>git checkout development</code></li>
  <li>download and install dependencies<br>
   <code>sudo apt-get install ros-hydro-desktop-full</code><br>
   <code>sudo apt-get install ros-hydro-pr2-controller-interface</code><br>
   <code>sudo apt-get install ros-hydro-pr2-ethercat-drivers</code><br>
   <code>sudo apt-get install ros-hydro-pr2-hardware-interface</code><br>
   <code>sudo apt-get install ros-hydro-pr2-common</code><br></li>
  <li>switch to the workspace directory sr_ronex_ws and for a debug build type<br>
   <code>cd ..</code><br>
   <code>catkin_make -DCMAKE_BUILD_TYPE=Debug</code></li>
 </ol>
</p>

<h3>Run Tests</h3>
<p>
 <ol>
  <li>switch to the build sub-folder of the workspace folder and ran make tests e.g.<br>
   <code>cd sr_ronex_ws/build</code><br>
   <code>make tests</code></li>
  <li>then ran make test to actually run the tests<br>
   <code>make test</code></li>
  <li>alternatively, the above commands are aggregated in the following<br>
   <code>make run_tests</code></li>
 </ol>
<p>

</html>
</body>