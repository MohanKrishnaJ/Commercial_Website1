# Ex02 Commercial Website
## Date: 08/12/2026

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
### Index.html
```.html

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Luméa Beauty - Skincare Store</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <header>
        <nav class="navbar">
            <h1 class="logo">LUMÉA</h1>

            <div class="nav-links">
                <a href="#">Home</a>
                <a href="#products">Shop</a>
                <a href="#categories">Categories</a>
                <a href="#about">About Us</a>
                <a href="#contact">Contact</a>
            </div>
        </nav>
    </header>

    <section class="hero">
        <div class="hero-content">
            <h2>Glow Naturally, Every Day</h2>
            <p>Discover skincare that brings out your natural beauty.</p>
            <a href="#products" class="shop-btn">Explore Collection</a>
        </div>
    </section>

    <section class="categories" id="categories">
        <h2>Explore Our Collections</h2>

        <div class="category-container">
            <div class="category">Face Care</div>
            <div class="category">Body Care</div>
            <div class="category">Skin Essentials</div>
            <div class="category">Natural Beauty</div>
        </div>
    </section>

    <section class="products" id="products">
        <h2>Our Best Sellers</h2>

        <div class="product-container">

            <div class="product-card">
                <img src="https://images.unsplash.com/photo-1608248543803-ba4f8c70ae0b?w=500" alt="Face Cream">
                <h3>Hydrating Face Cream</h3>
                <p>₹899</p>
                <button>Shop Now</button>
            </div>

            <div class="product-card">
                <img src="https://images.unsplash.com/photo-1601049541289-9b1b7bbbfe19?w=500" alt="Skincare Serum">
                <h3>Vitamin C Serum</h3>
                <p>₹1,199</p>
                <button>Shop Now</button>
            </div>

            <div class="product-card">
                <img src="https://images.unsplash.com/photo-1556229010-6c3f2c9ca5f8?w=500" alt="Skincare Lotion">
                <h3>Body Moisturizer</h3>
                <p>₹699</p>
                <button>Shop Now</button>
            </div>

            <div class="product-card">
                <img src="https://images.unsplash.com/photo-1556228720-195a672e8a03?w=500" alt="Beauty Products">
                <h3>Daily Skin Care Kit</h3>
                <p>₹1,499</p>
                <button>Shop Now</button>
            </div>

        </div>
    </section>

    <section class="offer">
        <h2>A Little Love for Your Skin!</h2>
        <p>Enjoy up to 40% OFF on our selected skincare collections.</p>
        <a href="#products">Discover Offers</a>
    </section>

    <section class="about" id="about">
        <h2>About Luméa</h2>
        <p>
            Luméa Beauty is a skincare brand dedicated to making
            everyday skincare simple, refreshing and enjoyable.
            We believe that natural beauty begins with taking
            care of yourself. Discover products designed to make
            your skincare routine feel special.
        </p>
    </section>

    <footer id="contact">
        <h2>LUMÉA BEAUTY</h2>
        <p>Feel Good. Glow Naturally.</p>
        <p>Email: hello@lumeabeauty.com</p>
        <p>Instagram | Facebook | Pinterest</p>
        <p>© 2026 Luméa Beauty. All Rights Reserved.</p>
    </footer>

</body>
</html>

```

### style.css
```.css

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: 'Segoe UI', Arial, sans-serif;
}

body {
    background-color: #f8f7f0;
    color: #354b40;
}

.navbar {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 22px 8%;
    background-color: #344e41;
    color: white;
}

.logo {
    color: #e6c9a8;
    font-size: 30px;
    letter-spacing: 4px;
}

.nav-links {
    display: flex;
    gap: 30px;
}

.nav-links a {
    color: white;
    text-decoration: none;
    font-size: 16px;
}

.nav-links a:hover {
    color: #e6c9a8;
}

.hero {
    height: 380px;
    background: linear-gradient(120deg, #344e41, #82977b);
    display: flex;
    align-items: center;
    justify-content: center;
    text-align: center;
    color: white;
    padding: 20px;
}

.hero-content h2 {
    font-size: 42px;
    margin-bottom: 15px;
}

.hero-content p {
    font-size: 18px;
    margin-bottom: 25px;
}

.shop-btn {
    display: inline-block;
    background-color: #e6c9a8;
    color: #344e41;
    padding: 13px 28px;
    text-decoration: none;
    border-radius: 25px;
    font-weight: bold;
}

.shop-btn:hover {
    background-color: white;
}

.categories {
    padding: 45px 8%;
    text-align: center;
}

.categories h2,
.products h2 {
    margin-bottom: 30px;
    font-size: 29px;
    color: #344e41;
}

.category-container {
    display: flex;
    justify-content: center;
    gap: 20px;
    flex-wrap: wrap;
}

.category {
    background-color: #e8ede2;
    padding: 25px 40px;
    border-radius: 12px;
    font-weight: bold;
    box-shadow: 0 3px 10px #dce2d7;
    transition: 0.3s;
}

.category:hover {
    background-color: #d3dfce;
    transform: translateY(-5px);
}

.products {
    padding: 45px 8%;
    text-align: center;
}

.product-container {
    display: flex;
    justify-content: center;
    gap: 25px;
    flex-wrap: wrap;
}

.product-card {
    background-color: white;
    width: 230px;
    padding: 16px;
    border-radius: 15px;
    box-shadow: 0 4px 12px #dce2d7;
    transition: transform 0.3s;
}

.product-card:hover {
    transform: translateY(-8px);
}

.product-card img {
    width: 100%;
    height: 190px;
    object-fit: cover;
    border-radius: 10px;
}

.product-card h3 {
    margin: 15px 0 10px;
    color: #344e41;
}

.product-card p {
    color: #b77c65;
    font-size: 19px;
    font-weight: bold;
    margin-bottom: 15px;
}

.product-card button {
    background-color: #344e41;
    color: white;
    border: none;
    padding: 11px 25px;
    border-radius: 20px;
    cursor: pointer;
}

.product-card button:hover {
    background-color: #82977b;
}

.offer {
    background-color: #e6c9a8;
    text-align: center;
    padding: 50px 20px;
    color: #344e41;
}

.offer h2 {
    font-size: 30px;
    margin-bottom: 15px;
}

.offer p {
    margin-bottom: 22px;
}

.offer a {
    display: inline-block;
    background-color: #344e41;
    color: white;
    padding: 12px 28px;
    text-decoration: none;
    border-radius: 25px;
}

.offer a:hover {
    background-color: #82977b;
}

.about {
    padding: 45px 12%;
    text-align: center;
    background-color: #f8f7f0;
}

.about h2 {
    margin-bottom: 20px;
    color: #344e41;
}

.about p {
    line-height: 1.8;
}

footer {
    background-color: #344e41;
    color: white;
    text-align: center;
    padding: 35px;
}

footer h2 {
    color: #e6c9a8;
    margin-bottom: 12px;
    letter-spacing: 3px;
}

footer p {
    margin: 10px;
}

@media (max-width: 650px) {
    .navbar {
        flex-direction: column;
        gap: 18px;
    }

    .nav-links {
        flex-wrap: wrap;
        justify-content: center;
        gap: 15px;
    }

    .hero-content h2 {
        font-size: 30px;
    }

    .category {
        width: 100%;
    }
}

```

## OUTPUT
<img width="1917" height="1146" alt="image" src="https://github.com/user-attachments/assets/6e103550-93c5-4d7f-9130-45c08fb3c179" />

<img width="1917" height="1147" alt="image" src="https://github.com/user-attachments/assets/2bef822c-2607-4ce1-8934-e92bdae4e398" />

<img width="1917" height="1147" alt="image" src="https://github.com/user-attachments/assets/460dc24d-3d06-4a7c-a646-7816f024f9eb" />



## RESULT
The program for creating commercial website using CSS Flexbox is executed successfully.
