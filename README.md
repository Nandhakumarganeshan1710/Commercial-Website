# Ex02 Commercial Website
## Date: 30-11-2026

## AIM
To create a commercial website using CSS Flexbox.

## ALGORITHM
### STEP 1
Create an HTML file (index.html)

### STEP 2
Create a CSS file (style.css)

### STEP 3
Include a navigation bar with links to different sections.

### STEP 4
Add structured sections for Homepage, Products / Services, About Us, Contact Details and User Account.

### STEP 5
Include social media links at the footer with copyright information.

### STEP 6
Define global styles for fonts, colors, and layout.

### STEP 7
Style the header, navigation bar, and sections.

### STEP 8
Use Flexbox for layout design.

### STEP 9
Add hover effects and transitions for interactivity.

### STEP 10
Add Images and Media.

### STEP 11
Use optimized images for a professional look.

### STEP 12
Open the HTML file in a browser to check layout and functionality.

### STEP 13
Fix styling issues and refine content placement.

### STEP 14
Deploy the website.

### STEP 15
Upload to GitHub Pages for free hosting.

## PROGRAM
~~~
index.html

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>TECHNOVA | Online Store</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <!-- Navigation Bar -->
    <header>
        <nav class="navbar">
            <h2 class="logo">TECHNOVA.</h2>
            <ul>
                <li><a href="#home">Home</a></li>
                <li><a href="#products">Products</a></li>
                <li><a href="#about">About</a></li>
                <li><a href="#contact">Contact</a></li>
            </ul>
            <a href="#products" class="nav-btn">Shop Now</a>
        </nav>
    </header>

    <!-- Home Section -->
    <section class="hero" id="home">
        <div class="hero-content">
            <p class="tagline">WELCOME TO TECHNOVA</p>
            <h1>Technology That<br>Moves You Forward.</h1>
            <p>Discover amazing gadgets and upgrade your everyday life.</p>
            <a href="#products" class="btn">Explore Products</a>
        </div>
    </section>

    <!-- Products Section -->
    <section class="products" id="products">
        <h2>Our Products</h2>
        <p class="subtitle">Explore our latest collection</p>

        <div class="product-container">

            <div class="product-card">
                <img src="https://images.unsplash.com/photo-1505740420928-5e560c06d30e?w=600" alt="Headphones">
                <h3>Wireless Headphones</h3>
                <p>₹1,999</p>
                <button>Buy Now</button>
            </div>

            <div class="product-card">
                <img src="https://images.unsplash.com/photo-1523275335684-37898b6baf30?w=600" alt="Smart Watch">
                <h3>Smart Watch</h3>
                <p>₹2,499</p>
                <button>Buy Now</button>
            </div>

            <div class="product-card">
                <img src="https://images.unsplash.com/photo-1503602642458-232111445657?w=600" alt="Chair">
                <h3>Modern Accessories</h3>
                <p>₹1,499</p>
                <button>Buy Now</button>
            </div>

        </div>
    </section>

    <!-- About Section -->
    <section class="about" id="about">
        <h2>About TECHNOVA</h2>
        <p>
            TECHNOVA is an online commercial store offering
            quality products, modern designs and a great
            shopping experience for everyone.
        </p>
    </section>

    <!-- Contact Section -->
    <section class="contact" id="contact">
        <h2>Contact Us</h2>
        <p>Email: technova@example.com</p>
        <p>Phone: +91 98765 43210</p>
    </section>

    <!-- Footer -->
    <footer>
        <p>© 2026 TECHNOVA. All Rights Reserved.</p>
    </footer>

</body>
</html>

style.css


/* General Settings */
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: Arial, sans-serif;
}

html {
    scroll-behavior: smooth;
}

body {
    background: #f8f9fc;
    color: #222;
}

/* Navigation */
header {
    background: #101828;
    padding: 20px 8%;
}

.navbar {
    display: flex;
    justify-content: space-between;
    align-items: center;
}

.logo {
    color: white;
    font-size: 28px;
}

.navbar ul {
    display: flex;
    list-style: none;
    gap: 30px;
}

.navbar a {
    color: white;
    text-decoration: none;
}

.navbar ul a:hover {
    color: #00c2ff;
}

.nav-btn {
    background: #00a8e8;
    padding: 12px 20px;
    border-radius: 5px;
}

/* Home */
.hero {
    min-height: 450px;
    display: flex;
    align-items: center;
    padding: 60px 10%;
    background: linear-gradient(120deg, #101828, #174b70);
    color: white;
}

.hero-content {
    max-width: 600px;
}

.tagline {
    color: #00c2ff;
    letter-spacing: 3px;
    margin-bottom: 20px;
}

.hero h1 {
    font-size: 48px;
    margin-bottom: 20px;
}

.hero-content > p:not(.tagline) {
    line-height: 1.7;
    margin-bottom: 25px;
}

.btn {
    display: inline-block;
    background: #00a8e8;
    color: white;
    text-decoration: none;
    padding: 14px 25px;
    border-radius: 5px;
}

/* Products */
.products {
    padding: 70px 8%;
    text-align: center;
}

.products h2,
.about h2,
.contact h2 {
    font-size: 32px;
    margin-bottom: 12px;
}

.subtitle {
    color: #777;
    margin-bottom: 35px;
}

.product-container {
    display: flex;
    justify-content: center;
    gap: 25px;
    flex-wrap: wrap;
}

.product-card {
    background: white;
    width: 280px;
    padding: 18px;
    border-radius: 12px;
    box-shadow: 0 4px 15px rgba(0,0,0,0.08);
    transition: transform 0.3s;
}

.product-card:hover {
    transform: translateY(-8px);
}

.product-card img {
    width: 100%;
    height: 190px;
    object-fit: cover;
    border-radius: 8px;
}

.product-card h3 {
    margin: 18px 0 10px;
}

.product-card p {
    color: #008bc7;
    font-weight: bold;
    margin-bottom: 15px;
}

.product-card button {
    background: #101828;
    color: white;
    border: none;
    padding: 12px 25px;
    border-radius: 5px;
    cursor: pointer;
}

.product-card button:hover {
    background: #00a8e8;
}

/* About */
.about {
    background: #eaf4fa;
    text-align: center;
    padding: 65px 12%;
}

.about p {
    max-width: 700px;
    margin: auto;
    line-height: 1.8;
    color: #555;
}

/* Contact */
.contact {
    text-align: center;
    padding: 60px 10%;
}

.contact p {
    margin: 12px;
}

/* Footer */
footer {
    background: #101828;
    color: white;
    text-align: center;
    padding: 22px;
}

/* Mobile Responsive Design */
@media (max-width: 700px) {
    .navbar {
        flex-direction: column;
        gap: 20px;
    }

    .navbar ul {
        gap: 15px;
        flex-wrap: wrap;
        justify-content: center;
    }

    .hero h1 {
        font-size: 34px;
    }

    .product-container {
        flex-direction: column;
        align-items: center;
    }
}


## OUTPUT
<img width="959" height="539" alt="Screenshot 2026-11-30 133958" src="https://github.com/user-attachments/assets/509648d0-1ddb-46a7-b02d-295bbb2c74df" />
<img width="944" height="498" alt="Screenshot 2026-11-30 134009" src="https://github.com/user-attachments/assets/ed9f16b4-3bf8-4293-8f61-e05eb017f011" />

<img width="959" height="539" alt="Screenshot 2026-11-30 134020" src="https://github.com/user-attachments/assets/5feb1116-8c7d-4311-83f4-0f75249047aa" />


## RESULT
The program for creating commercial website using CSS Flexbox is executed successfully.

