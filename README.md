<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Feeries Pellets - Premium Animal Feed</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 0;
            padding: 0;
            background-color: #f4f4f4;
            color: #333;
        }
        header {
            background-color: #4CAF50;
            color: white;
            padding: 1em 0;
            text-align: center;
        }
        nav {
            background-color: #333;
            color: white;
            padding: 0.5em 0;
            text-align: center;
        }
        nav a {
            color: white;
            margin: 0 15px;
            text-decoration: none;
        }
        .container {
            width: 80%;
            margin: auto;
            overflow: hidden;
            padding: 20px 0;
        }
        .product-section {
            background-color: white;
            padding: 20px;
            margin-bottom: 20px;
            border-radius: 8px;
            box-shadow: 0 2px 4px rgba(0,0,0,0.1);
            display: flex;
            flex-wrap: wrap;
            gap: 20px;
            justify-content: center;
        }
        .product-card {
            border: 1px solid #ddd;
            padding: 15px;
            border-radius: 8px;
            width: 280px;
            text-align: center;
            box-shadow: 0 1px 3px rgba(0,0,0,0.1);
        }
        .product-card img {
            max-width: 100%;
            height: auto;
            border-radius: 4px;
            margin-bottom: 10px;
        }
        .product-card h3 {
            margin-top: 0;
            color: #4CAF50;
        }
        .product-card .price {
            font-size: 1.2em;
            color: #e67e22;
            margin-bottom: 10px;
        }
        .product-card button {
            background-color: #4CAF50;
            color: white;
            border: none;
            padding: 10px 20px;
            text-align: center;
            text-decoration: none;
            display: inline-block;
            font-size: 16px;
            margin-top: 10px;
            cursor: pointer;
            border-radius: 5px;
        }
        .about-section, .contact-section {
            background-color: white;
            padding: 20px;
            margin-bottom: 20px;
            border-radius: 8px;
            box-shadow: 0 2px 4px rgba(0,0,0,0.1);
        }
        footer {
            background-color: #333;
            color: white;
            text-align: center;
            padding: 1em 0;
            position: relative;
            bottom: 0;
            width: 100%;
        }
    </style>
</head>
<body>

    <header>
        <h1>Feeries Pellets</h1>
        <p>Premium Quality Animal Feed for Healthy Growth</p>
    </header>

    <nav>
        <a href="#products">Products</a>
        <a href="#about">About Us</a>
        <a href="#contact">Contact</a>
    </nav>

    <div class="container">
        <section id="products" class="product-section">
            <h2>Our Products</h2>
            <!-- Product 1 -->
            <div class="product-card">
                <h3>Feeries All-Purpose Pellets</h3>
                
                <p>Nutrient-rich feed suitable for a variety of animals. Promotes energy and vitality.</p>
                <p class="price">$25.00 / 20kg bag</p>
                <button>Add to Cart</button>
            </div>
            <!-- Product 2 -->
            <div class="product-card">
                <h3>Feeries Growth & Shine Pellets</h3>
                
                <p>Specialized formula for young animals, ensuring optimal growth and a healthy coat.</p>
                <p class="price">$30.00 / 20kg bag</p>
                <button>Add to Cart</button>
            </div>
            <!-- Product 3 -->
            <div class="product-card">
                <h3>Feeries Organic Grain Pellets</h3>
                
                <p>100% organic ingredients for a natural and wholesome diet for your animals.</p>
                <p class="price">$35.00 / 20kg bag</p>
                <button>Add to Cart</button>
            </div>
            <!-- Add more product cards as needed -->
        </section>

        <section id="about" class="about-section">
            <h2>About Feeries Pellets</h2>
            <p>At Feeries Pellets, we are dedicated to providing the highest quality animal feed to ensure the health and well-being of your livestock and pets. Our pellets are made from carefully selected ingredients, packed with essential nutrients to support optimal growth, energy, and vitality. We believe in sustainable practices and rigorous quality control to deliver products you can trust.</p>
            <p>Our commitment is to your animals' health, offering a range of pellets tailored to different needs, from general purpose to specialized growth formulas.</p>
        </section>

        <section id="contact" class="contact-section">
            <h2>Contact Us</h2>
            <p>Have questions or need to place a bulk order? We'd love to hear from you!</p>
            <p>Email: info@feeriespellets.com</p>
            <p>Phone: +1 (555) 123-4567</p>
            <p>Address: 123 Farm Lane, Rural Town, AG 98765</p>
            <p>Fill out the form below and we'll get back to you shortly:</p>
            <form action="#" method="POST">
                <p><label for="name">Name:</label><br><input type="text" id="name" name="name" required></p>
                <p><label for="email">Email:</label><br><input type="email" id="email" name="email" required></p>
                <p><label for="message">Message:</label><br><textarea id="message" name="message" rows="5" required></textarea></p>
                <p><button type="submit">Send Message</button></p>
            </form>
        </section>
    </div>

    <footer>
        <p>&copy; 2023 Feeries Pellets. All rights reserved.</p>
    </footer>

</body>
</html>
