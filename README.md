<!DOCTYPE html>
<html lang="en">
<head>
  <title>Bootstrap 4 Website Example</title>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap@4.6.2/dist/css/bootstrap.min.css">
  <script src="https://cdn.jsdelivr.net/npm/jquery@3.7.1/dist/jquery.slim.min.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/popper.js@1.16.1/dist/umd/popper.min.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/bootstrap@4.6.2/dist/js/bootstrap.bundle.min.js"></script>
<link rel="stylesheet" href="sitiller.css">
</head>
<body>

<div class="jumbotron text-center ap1" style="margin-bottom:0">
  <h1>dünyam</h1>

</div>

<nav class="navbar navbar-expand-sm bg-dark navbar-dark">
  <a class="navbar-brand" href="#">Navbar</a>
  <button class="navbar-toggler" type="button" data-toggle="collapse" data-target="#collapsibleNavbar">
    <span class="navbar-toggler-icon"></span>
  </button>
  <div class="collapse navbar-collapse" id="collapsibleNavbar">
    <ul class="navbar-nav">
      <li class="nav-item">
        <a class="nav-link" href="#">Link</a>
      </li>
      <li class="nav-item">
        <a class="nav-link" href="#">Link</a>
      </li>
      <li class="nav-item">
        <a class="nav-link" href="#">Link</a>
      </li>    
    </ul>
  </div>  
</nav>

<div class="container" style="margin-top:30px">
  <div class="row">
    <div class="col-sm-4">
      <h2>hakkımda</h2>
      <h5>fotoğrafım:</h5>
      <div class="fakeimg">
        <img src="profilbay.png" alt="">
      </div>

      <h3>link</h3>
    
      <ul class="nav nav-pills flex-column">
       <li class="nav-item">
          <a class="nav-link " href="index.html">anasayfa</a>
        </li>
        <li class="nav-item">
          <a class="nav-link" href="sayfa1.html">sayfa1</a>
        </li>
        <li class="nav-item">
          <a class="nav-link" href="sayfa2.html">sayfa2</a>
        </li>
        <li class="nav-item">
          <a class="nav-link " href="sayfa3.html">sayfa3</a>
        </li>
        <li class="nav-item">
          <a class="nav-link " href="sayfa4.html">sayfa4</a>
        </li>
        <li class="nav-item">
          <a class="nav-link active" href="sayfa5.html">sayfa5</a>
        </li>
         <li class="nav-item">
          <a class="nav-link " href="sayfa6.html">sayfa6</a>
        </li>
         <li class="nav-item">
          <a class="nav-link " href="sayfa7.html">sayfa7</a>
        </li>
         <li class="nav-item">
          <a class="nav-link " href="sayfa8.html">sayfa8</a>
        </li>
      </ul>
      <hr class="d-sm-none">
    </div>
    <div class="col-sm-8">
      <h2>hayatım</h2>
      <form action="/index.html">  
   <div class="form-group"> 
     <label >Kullanıcı Adı:</label> <input type="text" class="form-control" >
   </div>
   <div class="form-group">
     <label >Şifre:</label> <input type="password" class="form-control">
   </div>
 </form>
  <div class="form-group">
   <label">Açıklama:</label> <textarea class="form-control" rows="3"> </textarea>
 </div>
<div class="form-group">
<label>Öğrenim Durumu:</label>
    <select class="form-control">
<option>İlkokul</option>  <option>Ortaokul</option>  <option>Lise</option>        
    </select>
 </div>
 <div class="form-check-inline">        
<label class="form-check-label">
     <input type="checkbox" class="form-check-input">Web tasarım yapabiliyorum. </label>
 </div>   
 <div class="form-check-inline">           
<label class="form-check-label">
<input type="checkbox" class="form-check-input">Mobil uygulama yapabiliyorum. </
label>
 </div>
 <div class="form-check"> 
<label class="form-check-label">
<input type="radio" class="form-check-input"> name="secim">Mezun </label>
 </div>
 <div class="form-check"> 
<label class="form-check-label">
<input type="radio" class="form-check-input"> name="secim">Mezun değil </label>
 </div>
     
</div>
</div>

<div class="jumbotron text-center" style="margin-bottom:0">
  <p>Footer</p>
</div>

</body>
</html>
