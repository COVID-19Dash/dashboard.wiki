# Issue "Create Navigation Bar for 3-Page Website" was completed

Alexander Chow has resolved this issue, creating the top navigation for the 3-page website. 

This was the code that was created:

CSS:
#navbar {
  overflow: hidden;
  background-color: grey;
  position: fixed;
  width: 100%;
  top: 0;
    
}
#navbar a {
  float: left;
  display: block;
  color: black;
  text-align: center;
  padding: 8px 12px;
  text-decoration: none;
  font-size: 17px;
    
}
#navbar a:hover {
  background-color: black;
  color: white;
    
}
.active {
    background-color: blue;
    color:white;
}

HTML:
div id="navbar" style="z-index: 1">
          <a class=active href="index.html">Dashboard</a>
          <a href="mapinfo.html">Map Information</a>
          <a href="about.html">About</a>
        </div>