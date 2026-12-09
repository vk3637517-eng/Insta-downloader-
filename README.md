
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Instagram Reel Preview & Downloader</title>
<meta name="description" content="Preview public Instagram Reels and access authorized video downloads with Insta Downloader.">
<style>
*{box-sizing:border-box}
body{margin:0;font-family:Arial,sans-serif;background:#10101a;color:white}
header{text-align:center;padding:25px 15px}
.logo{font-size:28px;font-weight:bold;color:#ff65a3}
main{max-width:650px;margin:20px auto;padding:20px}
.panel{background:#1d1d2b;padding:22px;border-radius:15px}
h1{text-align:center;font-size:27px}
p{text-align:center;color:#c6c6d3;line-height:1.6}
input{width:100%;padding:15px;border:1px solid #555;border-radius:9px;background:#fff;color:#222;font-size:15px;margin:15px 0}
button{width:100%;padding:14px;border:0;border-radius:9px;background:linear-gradient(90deg,#833ab4,#fd1d1d,#fcb045);color:white;font-size:16px;font-weight:bold;cursor:pointer}
#preview{margin-top:20px;text-align:center}
#preview iframe{width:100%;max-width:400px;height:560px;border:0;border-radius:10px}
#message{margin-top:15px;font-size:14px;line-height:1.5}
footer{text-align:center;padding:25px 12px;color:#aaa;font-size:13px}
footer a{color:#ff83b4;margin:6px;text-decoration:none}
</style>
</head>
<body>
<header>
<div class="logo">Insta Downloader</div>
<p>Instagram Reel Preview & Authorized Video Downloads</p>
</header>

<main>
<div class="panel">
<h1>Instagram Reel Preview</h1>
<p>Paste a public Instagram Reel link below to check whether its preview is available.</p>

<input id="reelUrl" type="url" placeholder="Paste Instagram Reel URL here">

<button onclick="showPreview()">Preview Reel</button>

<div id="message"></div>
<div id="preview"></div>
</div>
</main>

<footer>
<p>Insta Downloader is an independent website and is not affiliated with Instagram or Meta.</p>
<a href="about.html">About Us</a>
<a href="contact.html">Contact Us</a>
<a href="privacy-policy.html">Privacy Policy</a>
<a href="terms.html">Terms</a>
<a href="how-to-download.html">How to Download</a>
</footer>

<script>
function showPreview(){
 const input=document.getElementById("reelUrl").value.trim();
 const message=document.getElementById("message");
 const preview=document.getElementById("preview");
 preview.innerHTML="";
 message.innerHTML="";

 let url;
 try{
   url=new URL(input);
 }catch(e){
   message.textContent="Please enter a valid Instagram Reel URL.";
   return;
 }

 const host=url.hostname.toLowerCase().replace(/^www\./,"");
 if(host!=="instagram.com" && host!=="instagr.am"){
   message.textContent="Please enter a link from instagram.com.";
   return;
 }

 const match=url.pathname.match(/^\/(reel|reels|p)\/([A-Za-z0-9_-]+)/);
 if(!match){
   message.textContent="Please enter a valid public Reel or post link.";
   return;
 }

 const postUrl="https://www.instagram.com/"+match[1]+"/"+match[2]+"/";
 const embed=document.createElement("iframe");
 embed.src=postUrl+"embed";
 embed.setAttribute("allowfullscreen","");
 embed.setAttribute("loading","lazy");
 preview.appendChild(embed);

 message.textContent="Preview requested. If Instagram permits embedding this public post, it will appear below. Download is not available until an authorized video source is connected.";
}
</script>
</body>
</html>

