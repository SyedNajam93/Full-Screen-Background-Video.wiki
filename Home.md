
<!DOCTYPE html>
<html>
<head>
 <title>CodeBfreaker Tutorials</title>
  <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.2.1/jquery.min.js"></script>
<link rel="stylesheet" type="text/css" href="BackgroundVideo.css">    
</head>   
<body>
    

<video id="bgvid">
<source src="BestWorkout.mp4" type="video/mp4">
    
</video>
    
<div id="BackGvid">
<h1>Full Screen Work Out Video</h1> 
<p>Designed by CodeBreaker Tutorial</p>
<p>Plz Dont forget to subcribe</p>
    
    
    
    
<button onclick="playVid()" type="button">Play Video</button>
<button onclick="pauseVid()" type="button">Pause Video</button>  
    
</div>    
    
        

The inline Javascript   

<script>

    
var vid = document.getElementById("bgvid");
    
var pauseButton = document.querySelector("#BackGvid button");
    
    
 function playVid(){
     vid.play();
 }   
    
   function pauseVid(){
     vid.pause();
 }   
     
    
    
</script>    
    
    
</body>
</html>