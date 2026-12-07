Ex02 Commercial Website
# Date:7-12-26
# reg no :212225240053
# AIM
To create a commercial website using CSS Flexbox.

# ALGORITHM
# STEP 1
Create an HTML file (index.html)

# STEP 2
Create a CSS file (style.css)

# STEP 3
Include a navigation bar with links to different sections.

# STEP 4
Add structured sections for Homepage, Products / Services, About Us, Contact Details and User Account.

# STEP 5
Include social media links at the footer with copyright information.

# STEP 6
Define global styles for fonts, colors, and layout.

# STEP 7
Style the header, navigation bar, and sections.

# STEP 8
Use Flexbox for layout design.

# STEP 9
Add hover effects and transitions for interactivity.

# STEP 10
Add Images and Media.

# STEP 11
Use optimized images for a professional look.

# STEP 12
Open the HTML file in a browser to check layout and functionality.

# STEP 13
Fix styling issues and refine content placement.

# STEP 14
Deploy the website.

# STEP 15
Upload to GitHub Pages for free hosting.

# PROGRAM
index.html

```

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Glow & Glam - Makeup Store</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

<!-- Navigation -->
<header>
    <a href="#home" class="logo">🌸 Glow & Glam</a>

    <nav>
        <a href="#home">Home</a>
        <a href="#products">Products</a>
        <a href="#about">About Us</a>
        <a href="#contact">Contact</a>
        <a href="#account">My Account</a>
    </nav>

    <div class="icons">♡　🛒</div>
</header>

<!-- HOME PAGE -->
<section id="home">

    <div class="hero">
        <div class="hero-content">
            <h1>Welcome to Glow & Glam</h1>
            <p>Unleash Your Beauty with the Best Makeup Products</p>
            <a href="#products" class="btn">Shop Now →</a>
        </div>

        <img src="https://images.unsplash.com/photo-1534528741775-53994a69daeb?w=800"
             alt="Beauty Collection">
    </div>

    <div class="heading">
        <h2>Our Makeup Collection</h2>
        <p>Discover Your Beauty Essentials</p>
    </div>

    <div class="featured-products">

        <div class="product-card">
            <img src="https://images.unsplash.com/photo-1586495777744-4413f21062fa?w=500" alt="Lipstick">
            <h3>Matte Lipstick</h3>
            <p>Price: ₹499</p>
            <button>Buy Now</button>
        </div>

        <div class="product-card">
            <img src="https://images.unsplash.com/photo-1596462502278-27bfdc403348?w=500" alt="Eyeshadow">
            <h3>Eyeshadow Palette</h3>
            <p>Price: ₹899</p>
            <button>Buy Now</button>
        </div>

        <div class="product-card">
            <img src="https://images.unsplash.com/photo-1522335789203-aabd1fc54bc9?w=500" alt="Makeup Kit">
            <h3>Makeup Kit</h3>
            <p>Price: ₹1,299</p>
            <button>Buy Now</button>
        </div>

        <div class="product-card">
            <img src="https://images.unsplash.com/photo-1512496015851-a90fb38ba796?w=500" alt="Beauty Products">
            <h3>Beauty Essentials</h3>
            <p>Price: ₹699</p>
            <button>Buy Now</button>
        </div>

    </div>

    <div class="view-all">
        <a href="#products" class="btn">View All Products →</a>
    </div>

</section>

<!-- PRODUCTS PAGE -->
<section id="products">

    <div class="product-banner">
        <h1>Our Makeup Collection</h1>
        <p>Discover Your Beauty Essentials</p>
    </div>

    <div class="shop-layout">

        <!-- Filters -->
        <aside class="filter-box">
            <h2>☰ Filter By</h2>

            <h3>Category</h3>
            <label><input type="checkbox"> Lip Makeup</label>
            <label><input type="checkbox"> Eye Makeup</label>
            <label><input type="checkbox"> Face Makeup</label>
            <label><input type="checkbox"> Skincare</label>

            <hr>

            <h3>Price Range</h3>
            <label><input type="checkbox"> Below ₹500</label>
            <label><input type="checkbox"> ₹500 – ₹1000</label>
            <label><input type="checkbox"> ₹1000 – ₹1500</label>
            <label><input type="checkbox"> Above ₹1500</label>

            <button>Apply Filters</button>
        </aside>

        <!-- Product Grid -->
        <div class="shop-products">

            <div class="sort">
                <label>Sort By:</label>
                <select>
                    <option>Popularity</option>
                    <option>Price: Low to High</option>
                    <option>Price: High to Low</option>
                </select>
            </div>

            <div class="product-grid">

                <div class="product-card">
                    <img src="https://images.unsplash.com/photo-1586495777744-4413f21062fa?w=500" alt="Lipstick">
                    <h3>Matte Lipstick</h3>
                    <p class="rating">★★★★★ 4.8 (12k)</p>
                    <p class="price">₹499</p>
                    <button>Add to Cart</button>
                </div>

                <div class="product-card">
                    <img src="https://images.unsplash.com/photo-1596462502278-27bfdc403348?w=500" alt="Eyeshadow">
                    <h3>Eyeshadow Palette</h3>
                    <p class="rating">★★★★★ 4.7 (8k)</p>
                    <p class="price">₹899</p>
                    <button>Add to Cart</button>
                </div>

                <div class="product-card">
                    <img src="https://images.unsplash.com/photo-1522335789203-aabd1fc54bc9?w=500" alt="Foundation">
                    <h3>Foundation</h3>
                    <p class="rating">★★★★★ 4.6 (10k)</p>
                    <p class="price">₹799</p>
                    <button>Add to Cart</button>
                </div>

                <div class="product-card">
                    <img src="https://images.unsplash.com/photo-1512496015851-a90fb38ba796?w=500" alt="Compact">
                    <h3>Compact Powder</h3>
                    <p class="rating">★★★★★ 4.7 (7k)</p>
                    <p class="price">₹699</p>
                    <button>Add to Cart</button>
                </div>

                <div class="product-card">
                    <img src="https://images.unsplash.com/photo-1596462502278-27bfdc403348?w=500" alt="Mascara">
                    <h3>Mascara</h3>
                    <p class="rating">★★★★★ 4.6 (6k)</p>
                    <p class="price">₹599</p>
                    <button>Add to Cart</button>
                </div>

                <div class="product-card">
                    <img src="https://images.unsplash.com/photo-1522335789203-aabd1fc54bc9?w=500" alt="Blush">
                    <h3>Blush On</h3>
                    <p class="rating">★★★★★ 4.7 (5k)</p>
                    <p class="price">₹649</p>
                    <button>Add to Cart</button>
                </div>

                <div class="product-card">
                    <img src="https://images.unsplash.com/photo-1512496015851-a90fb38ba796?w=500" alt="Brushes">
                    <h3>Makeup Brush Set</h3>
                    <p class="rating">★★★★★ 4.8 (9k)</p>
                    <p class="price">₹1,099</p>
                    <button>Add to Cart</button>
                </div>

                <div class="product-card">
                    <img src="https://images.unsplash.com/photo-1608248543803-ba4f8c70ae0b?w=500" alt="Skincare">
                    <h3>Skin Care Cream</h3>
                    <p class="rating">★★★★★ 4.7 (6k)</p>
                    <p class="price">₹749</p>
                    <button>Add to Cart</button>
                </div>

            </div>
        </div>

    </div>
</section>

<!-- ABOUT US -->
<section id="about" class="about-section">

    <div class="heading">
        <h1>About Us</h1>
        <p>Beauty Beyond Boundaries</p>
    </div>

    <div class="about-content">
        <img src="https://images.unsplash.com/photo-1596462502278-27bfdc403348?w=800" alt="Makeup Collection">

        <div>
            <h2>Welcome to Glow & Glam!</h2>
            <p>
                Glow & Glam is your one-stop destination for premium
                makeup products. We believe in bringing out your natural
                beauty with high-quality and affordable products.
            </p>

            <h3>Because You Deserve to Shine!</h3>

            <p>💎 Premium Quality</p>
            <p>🚚 Fast Shipping</p>
            <p>🔒 Secure Payments</p>
            <p>☎ 24/7 Support</p>
        </div>
    </div>

    <div class="mission-vision">
        <div>
            <h2>Our Mission</h2>
            <p>To make beauty accessible to everyone with quality makeup products at affordable prices.</p>
        </div>

        <div>
            <h2>Our Vision</h2>
            <p>To become a trusted makeup brand and help everyone feel confident and beautiful.</p>
        </div>
    </div>

</section>

<!-- CONTACT -->
<section id="contact" class="contact-section">
    <h1>Contact Us</h1>
    <p>Email: support@glowandglam.com</p>
    <p>Phone: 9876543210</p>
    <p>Location: Chennai, Tamil Nadu</p>
</section>

<!-- ACCOUNT -->
<section id="account" class="account-section">
    <h1>My Account</h1>

    <form>
        <input type="text" placeholder="Enter Username" required>
        <input type="email" placeholder="Enter Email" required>
        <input type="password" placeholder="Enter Password" required>
        <button type="submit">Login</button>
    </form>
</section>

<!-- FOOTER -->
<footer>
    <div>
        <h2>Glow & Glam</h2>
        <p>Follow Us: Facebook | Instagram | YouTube</p>
    </div>

    <p>© 2026 Glow & Glam. All Rights Reserved.</p>
    <p>Shop Beauty. Feel Beautiful. ♡</p>
</footer>

</body>
</html>


```

style.css

```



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
    background: #fff7fa;
    color: #351326;
}

/* HEADER */
header {
    background: #301020;
    color: white;
    padding: 18px 3%;
    display: flex;
    justify-content: space-between;
    align-items: center;
    flex-wrap: wrap;
    gap: 15px;
}

.logo {
    color: #ff8bc0;
    text-decoration: none;
    font-size: 28px;
    font-weight: bold;
    font-style: italic;
}

nav {
    display: flex;
    gap: 25px;
    flex-wrap: wrap;
}

nav a {
    color: white;
    text-decoration: none;
    font-weight: bold;
}

nav a:hover {
    color: #ff8bc0;
}

.icons {
    color: #ff8bc0;
    font-size: 25px;
}

/* HOME HERO */
.hero {
    display: flex;
    align-items: center;
    justify-content: space-around;
    gap: 30px;
    background: #f8c0d6;
    padding: 30px 5%;
}

.hero-content {
    flex: 1;
}

.hero-content h1 {
    font-size: 38px;
    color: #321020;
    margin-bottom: 15px;
}

.hero-content p {
    font-size: 19px;
    font-style: italic;
    margin-bottom: 25px;
}

.hero img {
    width: 40%;
    height: 250px;
    object-fit: cover;
    border-radius: 15px;
}

.btn {
    display: inline-block;
    background: #dc267c;
    color: white;
    padding: 12px 25px;
    border-radius: 30px;
    text-decoration: none;
    font-weight: bold;
}

.btn:hover,
button:hover {
    background: #a8175a;
}

/* HEADINGS */
.heading {
    text-align: center;
    padding: 25px 10px;
}

.heading h2,
.heading h1 {
    color: #6c1745;
    margin-bottom: 10px;
    font-size: 30px;
}

.heading p {
    font-style: italic;
}

/* FEATURED PRODUCTS */
.featured-products {
    display: flex;
    justify-content: center;
    gap: 20px;
    padding: 10px 4% 25px;
    flex-wrap: wrap;
}

.product-card {
    background: white;
    border: 1px solid #f5d4e3;
    border-radius: 12px;
    text-align: center;
    padding: 10px;
    box-shadow: 0 3px 8px #ead3df;
    transition: 0.3s;
}

.featured-products .product-card {
    flex: 1 1 220px;
    max-width: 280px;
}

.product-card:hover {
    transform: translateY(-5px);
}

.product-card img {
    width: 100%;
    height: 175px;
    object-fit: cover;
    border-radius: 8px;
}

.product-card h3 {
    margin: 10px 0;
    color: #321020;
}

.product-card p {
    margin: 8px;
}

button {
    border: none;
    background: #df267d;
    color: white;
    padding: 10px 22px;
    border-radius: 25px;
    cursor: pointer;
    font-weight: bold;
}

.view-all {
    text-align: center;
    padding: 10px 0 30px;
}

/* PRODUCTS PAGE */
.product-banner {
    text-align: center;
    background: #f8c0d6;
    padding: 35px;
}

.product-banner h1 {
    color: #531535;
    font-size: 36px;
    margin-bottom: 10px;
}

.product-banner p {
    font-style: italic;
    font-size: 19px;
}

/* FILTER AND PRODUCTS */
.shop-layout {
    display: flex;
    align-items: flex-start;
    gap: 25px;
    padding: 25px 3%;
}

.filter-box {
    width: 230px;
    flex-shrink: 0;
    background: #fbddec;
    padding: 22px;
    border-radius: 12px;
}

.filter-box h2 {
    margin-bottom: 25px;
}

.filter-box h3 {
    margin: 18px 0 12px;
}

.filter-box label {
    display: block;
    margin: 12px 0;
}

.filter-box input {
    accent-color: #dc267c;
    margin-right: 8px;
}

.filter-box hr {
    border: 1px solid #edb4cf;
    margin: 20px 0;
}

.filter-box button {
    width: 100%;
    margin-top: 15px;
}

.shop-products {
    flex: 1;
    min-width: 0;
}

.sort {
    display: flex;
    justify-content: flex-end;
    gap: 10px;
    margin-bottom: 18px;
}

.sort select {
    padding: 9px;
    border: 1px solid #e9a9c8;
    border-radius: 8px;
}

.product-grid {
    display: grid;
    grid-template-columns: repeat(4, minmax(0, 1fr));
    gap: 18px;
}

.product-grid .product-card img {
    height: 170px;
}

.rating {
    color: #efa51b;
}

.price {
    color: #cf1769;
    font-size: 21px;
    font-weight: bold;
}

/* ABOUT US */
.about-section {
    padding-bottom: 30px;
}

.about-content {
    display: flex;
    align-items: center;
    gap: 35px;
    padding: 25px 5%;
}

.about-content img {
    width: 45%;
    height: 320px;
    object-fit: cover;
    border-radius: 15px;
}

.about-content div {
    flex: 1;
}

.about-content h2 {
    color: #8e2458;
    margin-bottom: 18px;
}

.about-content p {
    line-height: 1.7;
    margin-bottom: 12px;
}

.about-content h3 {
    color: #dc267c;
    margin: 18px 0;
}

.mission-vision {
    display: flex;
    gap: 25px;
    padding: 20px 5%;
}

.mission-vision div {
    flex: 1;
    background: #fbddec;
    padding: 25px;
    border-radius: 12px;
}

.mission-vision h2 {
    color: #8e2458;
    margin-bottom: 12px;
}

/* CONTACT */
.contact-section {
    background: #fbddec;
    padding: 40px;
    text-align: center;
}

.contact-section h1 {
    color: #8e2458;
    margin-bottom: 20px;
}

.contact-section p {
    margin: 12px;
}

/* ACCOUNT */
.account-section {
    padding: 40px 20px;
    text-align: center;
}

.account-section h1 {
    color: #8e2458;
    margin-bottom: 20px;
}

.account-section form {
    display: flex;
    flex-direction: column;
    gap: 15px;
    max-width: 380px;
    margin: auto;
}

.account-section input {
    padding: 13px;
    border: 1px solid #dfb1c8;
    border-radius: 7px;
}

/* FOOTER */
footer {
    background: #301020;
    color: white;
    display: flex;
    justify-content: space-between;
    align-items: center;
    flex-wrap: wrap;
    gap: 15px;
    padding: 25px 4%;
    text-align: center;
}

footer h2 {
    color: #ff8bc0;
}

/* RESPONSIVE DESIGN */
@media (max-width: 1000px) {
    .product-grid {
        grid-template-columns: repeat(2, minmax(0, 1fr));
    }
}

@media (max-width: 650px) {
    header {
        flex-direction: column;
    }

    nav {
        justify-content: center;
        gap: 15px;
    }

    .hero,
    .about-content,
    .mission-vision {
        flex-direction: column;
    }

    .hero img,
    .about-content img {
        width: 100%;
    }

    .shop-layout {
        flex-direction: column;
    }

    .filter-box {
        width: 100%;
    }

    .product-grid {
        grid-template-columns: 1fr;
    }
}

```
# OUTPUT
![alt text](<Screenshot 2026-12-07 223020.png>)

![alt text](<Screenshot 2026-12-07 223030.png>)

![alt text](<Screenshot 2026-12-07 223042.png>)


![alt text](<Screenshot 2026-12-07 223049.png>)

![alt text](<Screenshot 2026-12-07 223055.png>)


# RESULT
The program for creating commercial website using CSS Flexbox is executed successfully.
