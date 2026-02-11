# Fauzanweb
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>FauzanWeb - Website Bisnis Modern</title>
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;700&display=swap" rel="stylesheet">
    <style>
        *{margin:0;padding:0;box-sizing:border-box;font-family:'Poppins',sans-serif}
        body{background:#f4f8ff;color:#222}
        header{
            background:linear-gradient(135deg,#0a4bff,#2f7bff);
            color:white;
            padding:25px 60px;
            display:flex;
            justify-content:space-between;
            align-items:center;
            position:sticky;
            top:0;
            z-index:1000;
            box-shadow:0 4px 20px rgba(0,0,0,0.15);
        }
        header h1{font-size:26px;font-weight:700}
        nav a{
            color:white;
            text-decoration:none;
            margin-left:25px;
            font-weight:500;
            transition:0.3s
        }
        nav a:hover{color:#cfe0ff}

        .hero{
            min-height:90vh;
            display:flex;
            align-items:center;
            justify-content:space-between;
            padding:60px;
            background:linear-gradient(135deg,#0a4bff,#6fa3ff);
            color:white;
        }
        .hero-text{max-width:600px}
        .hero-text h2{font-size:48px;margin-bottom:20px}
        .hero-text p{font-size:18px;line-height:1.7;margin-bottom:30px}
        .btn{
            background:white;
            color:#0a4bff;
            padding:14px 28px;
            border-radius:30px;
            text-decoration:none;
            font-weight:600;
            transition:0.3s;
            box-shadow:0 10px 25px rgba(0,0,0,0.2);
        }
        .btn:hover{transform:translateY(-4px);box-shadow:0 15px 35px rgba(0,0,0,0.3)}

        section{padding:80px 60px}
        .section-title{text-align:center;margin-bottom:50px}
        .section-title h3{font-size:36px;color:#0a4bff}
        .section-title p{color:#555}

        .cards{
            display:grid;
            grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
            gap:30px;
        }
        .card{
            background:white;
            padding:35px;
            border-radius:20px;
            text-align:center;
            box-shadow:0 10px 25px rgba(0,0,0,0.1);
            transition:0.3s;
        }
        .card:hover{transform:translateY(-8px)}
        .card h4{margin:15px 0;color:#0a4bff}

        .contact{
            background:#0a4bff;
            color:white;
            text-align:center;
            padding:80px 30px;
        }
        .contact h3{font-size:36px;margin-bottom:20px}

        footer{
            background:#021a4d;
            color:white;
            text-align:center;
            padding:20px;
            font-size:14px;
        }

        @media(max-width:768px){
            .hero{flex-direction:column;text-align:center}
            .hero-text h2{font-size:36px}
        }
    </style>
</head>
<body>

<header>
    <h1>FauzanWeb</h1>
    <nav>
        <a href="#home">Home</a>
        <a href="#about">Tentang</a>
        <a href="#services">Layanan</a>
        <a href="#contact">Kontak</a>
    </nav>
</header>

<section class="hero" id="home">
    <div class="hero-text">
        <h2>Website Bisnis Modern & Profesional</h2>
        <p>FauzanWeb membantu bisnis Anda tampil lebih profesional, modern, dan terpercaya dengan desain website yang elegan dan responsif.</p>
        <a href="#contact" class="btn">Hubungi Kami</a>
    </div>
</section>

<section id="about">
    <div class="section-title">
        <h3>Tentang Kami</h3>
        <p>Solusi digital untuk perkembangan bisnis Anda</p>
    </div>
    <div style="max-width:900px;margin:auto;text-align:center;color:#555;line-height:1.8">
        FauzanWeb adalah platform layanan pembuatan website bisnis modern yang fokus pada desain profesional, kecepatan akses, dan kemudahan penggunaan. Kami membantu UMKM, startup, dan bisnis berkembang di dunia digital.
    </div>
</section>

<section id="services">
    <div class="section-title">
        <h3>Layanan Kami</h3>
        <p>Apa yang kami tawarkan</p>
    </div>
    <div class="cards">
        <div class="card">
            <h4>Web Development</h4>
            <p>Pembuatan website bisnis modern, cepat, dan responsif.</p>
        </div>
        <div class="card">
            <h4>Desain UI/UX</h4>
            <p>Tampilan profesional, menarik, dan ramah pengguna.</p>
        </div>
        <div class="card">
            <h4>Branding Digital</h4>
            <p>Membangun identitas bisnis Anda di dunia digital.</p>
        </div>
    </div>
</section>

<section class="contact" id="contact">
    <h3>Hubungi Kami</h3>
    <p>Siap membantu bisnis Anda naik level 🚀</p>
    <br>
    <a href="mailto:fauzan@email.com" class="btn">Email Kami</a>
</section>

<footer>
    <p>© 2026 FauzanWeb | Website Bisnis Modern</p>
</footer>

</body>
</html>
