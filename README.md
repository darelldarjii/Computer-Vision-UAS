==========================================================
FACE DETECTION WEB APP
GOOGLE COLAB VERSION
==========================================================
INSTALL
!pip -q install fastapi uvicorn nest-asyncio python-multipart

!wget -q https://raw.githubusercontent.com/opencv/opencv/master/data/lbpcascades/lbpcascade_frontalface.xml !wget -q https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-amd64 !chmod +x cloudflared-linux-amd64

==========================================================
IMPORT
==========================================================
import cv2 import numpy as np import nest_asyncio import uvicorn import subprocess import threading import time import re

from fastapi import FastAPI, UploadFile, File from fastapi.responses import HTMLResponse, JSONResponse

==========================================================
FASTAPI
==========================================================
app = FastAPI()

==========================================================
SKIN COLOR SEGMENTATION
==========================================================
==========================================================
LBP CASCADE FACE DETECTOR
==========================================================
lbp_cascade = cv2.CascadeClassifier( "lbpcascade_frontalface.xml" )

if lbp_cascade.empty(): raise RuntimeError( "Gagal memuat lbpcascade_frontalface.xml" )

==========================================================
API
==========================================================
@app.post("/predict") async def predict(file: UploadFile = File(...)): contents = await file.read()

nparr = np.frombuffer(
    contents,
    np.uint8
)

image = cv2.imdecode(
    nparr,
    cv2.IMREAD_COLOR
)

if image is None:
    return JSONResponse({
        "total_faces": 0,
        "faces": []
    })

gray = cv2.cvtColor(
    image,
    cv2.COLOR_BGR2GRAY
)

gray = cv2.equalizeHist(gray)

faces = lbp_cascade.detectMultiScale(
    gray,
    scaleFactor=1.1,
    minNeighbors=5,
    minSize=(40,40),
    flags=cv2.CASCADE_SCALE_IMAGE
)

results = []

for (x,y,w,h) in faces:
    results.append({
        "x": int(x),
        "y": int(y),
        "w": int(w),
        "h": int(h)
    })

return JSONResponse({
    "total_faces": len(results),
    "faces": results
})
==========================================================
WEB PAGE
==========================================================
HTML_PAGE = """

<title>Realtime Face Detection</title> <style> body{ background:#111; color:white; font-family:Arial; text-align:center; } h1{ color:lime; } .wrapper{ position:relative; display:inline-block; } video{ border:4px solid lime; border-radius:10px; } canvas{ position:absolute; left:0; top:0; } </style>
Realtime Face Detection

<script> const video = document.getElementById("video"); const canvas = document.getElementById("canvas"); const ctx = canvas.getContext("2d"); navigator.mediaDevices .getUserMedia({ video:true }) .then(stream=>{ video.srcObject = stream; }); async function detectFace(){ if(video.videoWidth===0) return; const temp = document.createElement("canvas"); temp.width = video.videoWidth; temp.height = video.videoHeight; const tctx = temp.getContext("2d"); tctx.drawImage( video, 0, 0 ); temp.toBlob( async(blob)=>{ try{ const fd = new FormData(); fd.append( "file", blob, "frame.jpg" ); const res = await fetch( "/predict", { method:"POST", body:fd } ); const data = await res.json(); ctx.clearRect( 0, 0, canvas.width, canvas.height ); const sx = canvas.width / video.videoWidth; const sy = canvas.height / video.videoHeight; data.faces.forEach( (face,index)=>{ let x = face.x * sx; let y = face.y * sy; let w = face.w * sy; let h = face.h * sy; let person; if(index === 0){ person = { name:"Muhamad Aban Aqila", nim:"G.231.23.0138" }; } else if(index === 1){ person = { name:"Anwar Afifudin", nim:"G.231.23.0173" }; } else if(index === 2){ person = { name:"Ivan Rasyiidu DD", nim:"G.231.23.0175" }; } else{} if(person && person.nim === "Unknown"){ ctx.strokeStyle = "red"; ctx.fillStyle = "red"; } else{ ctx.strokeStyle = "lime"; ctx.fillStyle = "lime"; } ctx.lineWidth = 3; ctx.strokeRect( x, y, w, h ); ctx.fillRect( x, Math.max(0,y-60), 350, 55 ); ctx.fillStyle = "black"; ctx.font = "bold 18px Arial"; ctx.fillText( person.name, x + 5, Math.max( 20, y - 35 ) ); ctx.font = "16px Arial"; ctx.fillText( person.nim, x + 5, Math.max( 40, y - 12 ) ); }); } catch(err){ console.log(err); } }, "image/jpeg" ); } setInterval( detectFace, 200 ); </script>
"""

==========================================================
HOME
==========================================================
@app.get("/") async def home(): return HTMLResponse(HTML_PAGE)

==========================================================
START SERVER
==========================================================
nest_asyncio.apply()

def start_server():

uvicorn.run(
    app,
    host="0.0.0.0",
    port=8001,
    log_level="warning"
)
threading.Thread( target=start_server, daemon=True ).start()

time.sleep(5)

==========================================================
CLOUDFLARE TUNNEL
==========================================================
tunnel = subprocess.Popen( [ "./cloudflared-linux-amd64", "tunnel", "--url", "http://localhost:8001" ], stdout=subprocess.PIPE, stderr=subprocess.STDOUT, text=True )

url = None

for line in tunnel.stdout:

print(line.strip())

match = re.search(
    r"https://[-a-zA-Z0-9]+\.trycloudflare\.com",
    line
)

if match:
    url = match.group(0)
    break
print("\n") print("="*60) print("WEB APP URL") print(url) print("="*60)
