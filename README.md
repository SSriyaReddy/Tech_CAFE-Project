<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Tech Cafe - Where Code Meets Coffee</title>
    <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css" rel="stylesheet">
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: "Gill Sans", sans-serif;
            line-height: 1.6;
            color: #4a4a4a;
            overflow-x: hidden;
            background: #f8f6f4;
        }

        /* Navigation */
        nav {
            position: fixed;
            top: 0;
            width: 100%;
            background: rgba(108, 99, 152, 0.95);
            backdrop-filter: blur(10px);
            padding: 1rem 5%;
            z-index: 1000;
            transition: all 0.3s ease;
        }

        .nav-container {
            display: flex;
            justify-content: space-between;
            align-items: center;
            max-width: 1200px;
            margin: 0 auto;
        }

        .logo {
            font-size: 1.8rem;
            font-weight: 700;
            color: #f8f6f4;
            text-decoration: none;
        }

        .nav-links {
            display: flex;
            list-style: none;
            gap: 2rem;
        }

        .nav-links a {
            color: #f8f6f4;
            text-decoration: none;
            font-weight: 500;
            transition: color 0.3s ease;
        }

        .nav-links a:hover {
            color: #c8b5e6;
        }

        .nav-icons {
            display: flex;
            gap: 1.5rem;
            align-items: center;
        }

        .nav-icon {
            background: rgba(248, 246, 244, 0.1);
            border: 2px solid rgba(248, 246, 244, 0.3);
            border-radius: 50%;
            width: 40px;
            height: 40px;
            display: flex;
            align-items: center;
            justify-content: center;
            cursor: pointer;
            transition: all 0.3s ease;
        }

        .nav-icon:hover {
            background: rgba(248, 246, 244, 0.2);
            border-color: #c8b5e6;
            transform: translateY(-2px);
        }

        .nav-icon i {
            color: #f8f6f4;
            font-size: 1.1rem;
            transition: color 0.3s ease;
        }

        .nav-icon:hover i {
            color: #c8b5e6;
        }

        .cart-badge {
            position: absolute;
            top: -8px;
            right: -8px;
            background: #c8b5e6;
            color: #4a4a4a;
            border-radius: 50%;
            width: 20px;
            height: 20px;
            font-size: 0.8rem;
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: 600;
        }

        /* Cart Modal */
        .cart-modal {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0, 0, 0, 0.5);
            z-index: 2000;
            display: none;
            align-items: center;
            justify-content: center;
        }

        .cart-content {
            background: #f8f6f4;
            border-radius: 15px;
            padding: 2rem;
            max-width: 600px;
            width: 90%;
            max-height: 80vh;
            overflow-y: auto;
            position: relative;
            box-shadow: 0 20px 60px rgba(108, 99, 152, 0.3);
        }

        .cart-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 2rem;
            padding-bottom: 1rem;
            border-bottom: 2px solid #e8e5e1;
        }

        .cart-title {
            font-size: 1.5rem;
            font-weight: 600;
            color: #4a4a4a;
        }

        .close-cart {
            background: none;
            border: none;
            font-size: 1.5rem;
            color: #6a6a6a;
            cursor: pointer;
            padding: 0.5rem;
            border-radius: 50%;
            transition: all 0.3s ease;
        }

        .close-cart:hover {
            background: #e8e5e1;
            color: #6c6398;
        }

        .cart-items {
            margin-bottom: 2rem;
        }

        .cart-item {
            display: flex;
            align-items: center;
            gap: 1rem;
            padding: 1rem;
            background: #f0ede9;
            border-radius: 10px;
            margin-bottom: 1rem;
        }

        .cart-item-image {
            width: 60px;
            height: 60px;
            background: linear-gradient(135deg, #6c6398, #c8b5e6);
            border-radius: 8px;
            display: flex;
            align-items: center;
            justify-content: center;
            color: #f8f6f4;
            font-size: 1.2rem;
            flex-shrink: 0;
        }

        .cart-item-details {
            flex: 1;
        }

        .cart-item-name {
            font-size: 1rem;
            font-weight: 600;
            color: #4a4a4a;
            margin-bottom: 0.25rem;
        }

        .cart-item-price {
            font-size: 0.9rem;
            color: #6c6398;
            font-weight: 500;
        }

        .cart-item-controls {
            display: flex;
            align-items: center;
            gap: 0.5rem;
        }

        .quantity-btn {
            background: #6c6398;
            color: #f8f6f4;
            border: none;
            width: 30px;
            height: 30px;
            border-radius: 50%;
            font-size: 1rem;
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
            transition: all 0.3s ease;
        }

        .quantity-btn:hover {
            background: #c8b5e6;
        }

        .quantity-display {
            min-width: 40px;
            text-align: center;
            font-weight: 600;
            color: #4a4a4a;
        }

        .remove-btn {
            background: #ff6b6b;
            color: #f8f6f4;
            border: none;
            padding: 0.5rem;
            border-radius: 5px;
            cursor: pointer;
            transition: all 0.3s ease;
            margin-left: 1rem;
        }

        .remove-btn:hover {
            background: #ff5252;
        }

        .cart-total {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 1rem 0;
            border-top: 2px solid #e8e5e1;
            margin-top: 1rem;
        }

        .total-label {
            font-size: 1.2rem;
            font-weight: 600;
            color: #4a4a4a;
        }

        .total-amount {
            font-size: 1.3rem;
            font-weight: 700;
            color: #6c6398;
        }

        .checkout-btn {
            width: 100%;
            background: linear-gradient(45deg, #6c6398, #c8b5e6);
            color: #f8f6f4;
            border: none;
            padding: 1rem;
            border-radius: 10px;
            font-size: 1.1rem;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s ease;
            margin-top: 1rem;
        }

        .checkout-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 5px 15px rgba(108, 99, 152, 0.3);
        }

        .empty-cart {
            text-align: center;
            padding: 2rem;
            color: #6a6a6a;
        }

        .empty-cart i {
            font-size: 3rem;
            color: #c8b5e6;
            margin-bottom: 1rem;
        }

        /* Add to Cart Button */
        .add-to-cart-btn {
            background: linear-gradient(45deg, #6c6398, #c8b5e6);
            color: #f8f6f4;
            border: none;
            padding: 0.5rem 1rem;
            border-radius: 20px;
            font-size: 0.85rem;
            font-weight: 500;
            cursor: pointer;
            transition: all 0.3s ease;
            margin-top: 0.5rem;
        }

        .add-to-cart-btn:hover {
            transform: translateY(-1px);
            box-shadow: 0 3px 10px rgba(108, 99, 152, 0.3);
        }

        .mobile-menu {
            display: none;
            color: #f8f6f4;
            font-size: 1.5rem;
            cursor: pointer;
        }

        /* Hero Section */
        .hero {
            height: 100vh;
            background: linear-gradient(135deg, rgba(108, 99, 152, 0.8), rgba(200, 181, 230, 0.4)),
                        url('data:image/svg+xml,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1200 600"><rect fill="%23f8f6f4" width="1200" height="600"/><circle fill="%236c6398" opacity="0.1" cx="200" cy="150" r="100"/><circle fill="%23c8b5e6" opacity="0.05" cx="800" cy="400" r="150"/><rect fill="%23b8b8b8" opacity="0.3" x="100" y="200" width="200" height="100" rx="10"/><rect fill="%23d1d1d1" opacity="0.2" x="700" y="100" width="150" height="80" rx="5"/></svg>') center/cover;
            display: flex;
            align-items: center;
            justify-content: center;
            text-align: center;
            color: #f8f6f4;
            position: relative;
        }

        .hero-content h1 {
            font-size: 4rem;
            font-weight: 700;
            margin-bottom: 1rem;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.3);
        }

        .hero-content .tagline {
            font-size: 1.5rem;
            font-weight: 300;
            margin-bottom: 2rem;
            color: #c8b5e6;
        }

        .cta-btn {
            background: linear-gradient(45deg, #6c6398, #c8b5e6);
            color: #f8f6f4;
            padding: 1rem 2rem;
            border: none;
            border-radius: 50px;
            font-size: 1.1rem;
            font-weight: 600;
            cursor: pointer;
            transition: transform 0.3s ease, box-shadow 0.3s ease;
            text-decoration: none;
            display: inline-block;
        }

        .cta-btn:hover {
            transform: translateY(-3px);
            box-shadow: 0 10px 30px rgba(108, 99, 152, 0.4);
        }

        /* Section Styling */
        section {
            padding: 5rem 5%;
            max-width: 1200px;
            margin: 0 auto;
        }

        .section-title {
            text-align: center;
            font-size: 2.5rem;
            font-weight: 600;
            margin-bottom: 3rem;
            color: #4a4a4a;
            position: relative;
        }

        .section-title::after {
            content: '';
            position: absolute;
            bottom: -10px;
            left: 50%;
            transform: translateX(-50%);
            width: 80px;
            height: 3px;
            background: linear-gradient(45deg, #6c6398, #c8b5e6);
        }

        /* About Section */
        .about {
            background: #f0ede9;
        }

        .about-content {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 3rem;
            align-items: center;
        }

        .about-text {
            font-size: 1.1rem;
            line-height: 1.8;
            color: #5a5a5a;
        }

        .about-image {
            width: 100%;
            height: 300px;
            background: linear-gradient(135deg, #6c6398, #c8b5e6);
            border-radius: 15px;
            display: flex;
            align-items: center;
            justify-content: center;
            color: #f8f6f4;
            font-size: 1.2rem;
            box-shadow: 0 15px 35px rgba(108, 99, 152, 0.3);
        }

        /* Menu Section */
        .menu-categories {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 3rem;
            margin-top: 2rem;
        }

        .menu-category {
            background: #f8f6f4;
            border-radius: 15px;
            padding: 2rem;
            box-shadow: 0 5px 20px rgba(108, 99, 152, 0.1);
            transition: transform 0.3s ease, box-shadow 0.3s ease;
            border: 1px solid #e8e5e1;
        }

        .menu-category:hover {
            transform: translateY(-5px);
            box-shadow: 0 15px 40px rgba(108, 99, 152, 0.15);
        }

        .category-title {
            font-size: 1.5rem;
            font-weight: 600;
            color: #6c6398;
            margin-bottom: 1.5rem;
            text-align: center;
        }

        .menu-item {
            display: flex;
            gap: 1rem;
            margin-bottom: 1.5rem;
            padding-bottom: 1.5rem;
            border-bottom: 1px solid #e8e5e1;
        }

        .menu-item:last-child {
            border-bottom: none;
            margin-bottom: 0;
        }

        .item-image {
            width: 80px;
            height: 80px;
            background: linear-gradient(135deg, #6c6398, #c8b5e6);
            border-radius: 10px;
            flex-shrink: 0;
            display: flex;
            align-items: center;
            justify-content: center;
            color: #f8f6f4;
            font-size: 1.5rem;
        }

        .item-details h4 {
            font-size: 1.1rem;
            font-weight: 600;
            color: #4a4a4a;
            margin-bottom: 0.5rem;
        }

        .item-details p {
            font-size: 0.9rem;
            color: #6a6a6a;
            margin-bottom: 0.5rem;
        }

        .item-price {
            font-size: 1rem;
            font-weight: 600;
            color: #6c6398;
        }

        /* Contact Section */
        .contact {
            background: #f0ede9;
        }

        .contact-content {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 3rem;
        }

        .contact-info {
            background: #f8f6f4;
            padding: 2rem;
            border-radius: 15px;
            box-shadow: 0 5px 20px rgba(108, 99, 152, 0.1);
            border: 1px solid #e8e5e1;
        }

        .contact-item {
            display: flex;
            align-items: center;
            gap: 1rem;
            margin-bottom: 1.5rem;
        }

        .contact-item i {
            color: #6c6398;
            font-size: 1.2rem;
            width: 20px;
        }

        .map-container {
            height: 300px;
            border-radius: 15px;
            overflow: hidden;
            box-shadow: 0 5px 20px rgba(108, 99, 152, 0.1);
            border: 1px solid #e8e5e1;
        }

        /* Feedback Section */
        .feedback-form {
            max-width: 600px;
            margin: 0 auto;
            background: #f8f6f4;
            padding: 2rem;
            border-radius: 15px;
            box-shadow: 0 5px 20px rgba(108, 99, 152, 0.1);
            border: 1px solid #e8e5e1;
        }

        .form-group {
            margin-bottom: 1.5rem;
        }

        .form-group label {
            display: block;
            margin-bottom: 0.5rem;
            font-weight: 500;
            color: #4a4a4a;
        }

        .form-group input,
        .form-group select,
        .form-group textarea {
            width: 100%;
            padding: 0.8rem;
            border: 2px solid #e8e5e1;
            border-radius: 8px;
            font-family: inherit;
            transition: border-color 0.3s ease;
            background: #f8f6f4;
        }

        .form-group input:focus,
        .form-group select:focus,
        .form-group textarea:focus {
            outline: none;
            border-color: #6c6398;
        }

        .submit-btn {
            background: linear-gradient(45deg, #6c6398, #c8b5e6);
            color: #f8f6f4;
            padding: 0.8rem 2rem;
            border: none;
            border-radius: 8px;
            font-size: 1rem;
            font-weight: 600;
            cursor: pointer;
            transition: transform 0.3s ease;
            width: 100%;
        }

        .submit-btn:hover {
            transform: translateY(-2px);
        }

        /* Responsive Design */
        @media (max-width: 768px) {
            .nav-links,
            .nav-icons {
                display: none;
            }

            .mobile-menu {
                display: block;
            }

            .hero-content h1 {
                font-size: 2.5rem;
            }

            .hero-content .tagline {
                font-size: 1.2rem;
            }

            .about-content,
            .contact-content {
                grid-template-columns: 1fr;
            }

            .menu-categories {
                grid-template-columns: 1fr;
            }

            section {
                padding: 3rem 5%;
            }
        }

        /* Animations */
        @keyframes fadeInUp {
            from {
                opacity: 0;
                transform: translateY(30px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        .fade-in {
            animation: fadeInUp 0.8s ease;
        }
    </style>
</head>
<body>
    <nav>
        <div class="nav-container">
            <a href="#home" class="logo">Tech Cafe</a>
            <ul class="nav-links">
                <li><a href="#home">Home</a></li>
                <li><a href="#about">About Us</a></li>
                <li><a href="#menu">Menu</a></li>
                <li><a href="#contact">Contact Us</a></li>
                <li><a href="#feedback">Feedback</a></li>
            </ul>
            <div class="nav-icons">
                <div class="nav-icon" id="searchIcon">
                    <i class="fas fa-search"></i>
                </div>
                <div class="nav-icon" id="loginIcon">
                    <i class="fas fa-user"></i>
                </div>
                <div class="nav-icon" id="cartIcon">
                    <i class="fas fa-shopping-cart"></i>
                    <span class="cart-badge" id="cartBadge">0</span>
                </div>
            </div>
            <div class="mobile-menu">
                <i class="fas fa-bars"></i>
            </div>
        </div>
    </nav>

    <section id="home" class="hero">
        <div class="hero-content fade-in">
            <h1>Tech Cafe</h1>
            <p class="tagline">Where Code Meets Coffee</p>
            <a href="#menu" class="cta-btn">Explore Menu</a>
        </div>
    </section>

    <section id="about" class="about">
        <h2 class="section-title">About Us</h2>
        <div class="about-content">
            <div class="about-text">
                <p>Welcome to Tech Cafe, our city's coolest spot for developers, students, and food lovers. We serve coffee, pizzas, pastries, and more with a creative twist — because innovation pairs best with great taste.</p>
                <p>Our unique atmosphere combines the energy of Silicon Valley with the comfort of your favorite neighborhood cafe. Whether you're debugging code, brainstorming the next big idea, or simply enjoying great food with friends, Tech Cafe is your perfect workspace and social hub.</p>
            </div>
            <div class="about-image">
                <div>
                    <i class="fas fa-coffee" style="font-size: 3rem; margin-bottom: 1rem;"></i>
                    <p>Cozy Tech Environment</p>
                </div>
            </div>
        </div>
    </section>

    <section id="menu" class="menu">
        <h2 class="section-title">Our Menu</h2>
        <div class="menu-categories">
            <div class="menu-category">
                <h3 class="category-title">Beverages</h3>
                <div class="menu-item">

                    <img src="https://www.allrecipes.com/thmb/Hqro0FNdnDEwDjrEoxhMfKdWfOY=/1500x0/filters:no_upscale():max_bytes(150000):strip_icc()/21667-easy-iced-coffee-ddmfs-4x3-0093-7becf3932bd64ed7b594d46c02d0889f.jpg" alt="Cold Coffee" class="item-image">
                    <div class="item-details">
                        <h4>Cold Coffee</h4>
                        <p>Smooth creamy brew served chilled</p>
                        <div class="item-price">$4.75</div>
                        <button class="add-to-cart-btn" onclick="addToCart('Cold Coffee', 4.75, 'fas fa-glass-whiskey')">Add to Cart</button>
                    </div>
                </div>
                <div class="menu-item">
                    <img src="https://www.sharmispassions.com/wp-content/uploads/2021/04/hot-chocolate-recipe4.jpg" alt="Hot Chocolate" class="item-image">
                    <div class="item-details">
                        <h4>Hot Chocolate</h4>
                        <p>Rich cocoa with whipped cream</p>
                        <div class="item-price">$5.25</div>
                        <button class="add-to-cart-btn" onclick="addToCart('Hot Chocolate', 5.25, 'fas fa-mug-hot')">Add to Cart</button>
                    </div>
                </div>
                <div class="menu-item">
                    <img src="https://cdn.gaiagoodhealth.com/wp-content/uploads/2024/08/07141124/green-tea-scaled.jpg" alt="Green Tea" class="item-image">
                    <div class="item-details">
                        <h4>Green Tea</h4>
                        <p>Fresh organic green tea blend</p>
                        <div class="item-price">$3.50</div>
                        <button class="add-to-cart-btn" onclick="addToCart('Green Tea', 3.50, 'fas fa-leaf')">Add to Cart</button>
                    </div>
                </div>
            </div>

            <div class="menu-category">
                <h3 class="category-title">Pizza</h3>
                <div class="menu-item">
                    <img src="https://i0.wp.com/cookingitalians.com/wp-content/uploads/2024/11/Margherita-Pizza.jpg?fit=1344%2C768&ssl=1" alt="Margherita Pizza" class="item-image">
                    <div class="item-details">
                        <h4>Margherita Supreme</h4>
                        <p>Fresh basil, mozzarella, tomato sauce</p>
                        <div class="item-price">$12.50</div>
                        <button class="add-to-cart-btn" onclick="addToCart('Margherita Supreme', 12.50, 'fas fa-pizza-slice')">Add to Cart</button>
                    </div>
                </div>
                <div class="menu-item">
                    <img src="https://www.moulinex-me.com/medias/?context=bWFzdGVyfHJvb3R8MTQzNTExfGltYWdlL2pwZWd8YUdObEwyaG1aQzh4TlRrMk9EWXlOVGM0TmpreE1DNXFjR2N8MmYwYzQ4YTg0MTgzNmVjYTZkMWZkZWZmMDdlMWFlMjRhOGIxMTQ2MTZkNDk4ZDU3ZjlkNDk2MzMzNDA5OWY3OA" alt="Pepperoni Pizza" class="item-image">
                    <div class="item-details">
                        <h4>Pepperoni Classic</h4>
                        <p>Spicy pepperoni with cheese</p>
                        <div class="item-price">$14.00</div>
                        <button class="add-to-cart-btn" onclick="addToCart('Pepperoni Classic', 14.00, 'fas fa-pizza-slice')">Add to Cart</button>
                    </div>
                </div>
                <div class="menu-item">
                    <img src="https://mrprabhu.in/uploads/products/202--1736798946.jpg" alt="Veggie Pizza" class="item-image">
                    <div class="item-details">
                        <h4>Veggie Delight</h4>
                        <p>Bell peppers, olives, mushrooms</p>
                        <div class="item-price">$13.00</div>
                        <button class="add-to-cart-btn" onclick="addToCart('Veggie Delight', 13.00, 'fas fa-pizza-slice')">Add to Cart</button>
                    </div>
                </div>
            </div>

            <div class="menu-category">
                <h3 class="category-title">Coffee</h3>
                <div class="menu-item">
                    <img src="https://cdn.shopify.com/s/files/1/0489/4205/files/coffee-in-cup.jpg?v=1751989786" alt="Espresso" class="item-image">
                    <div class="item-details">
                        <h4>Espresso Shot</h4>
                        <p>Strong Italian espresso</p>
                        <div class="item-price">$3.25</div>
                        <button class="add-to-cart-btn" onclick="addToCart('Espresso Shot', 3.25, 'fas fa-coffee')">Add to Cart</button>
                    </div>
                </div>
                <div class="menu-item">
                    <img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTCJ3IGNx0PaCBoQoHZzzAtUNiWNjGb9b3CmQ&s" alt="Cappuccino" class="item-image">
                    <div class="item-details">
                        <h4>Cappuccino</h4>
                        <p>Espresso with steamed milk foam</p>
                        <div class="item-price">$4.95</div>
                        <button class="add-to-cart-btn" onclick="addToCart('Cappuccino', 4.95, 'fas fa-coffee')">Add to Cart</button>
                    </div>
                </div>
                <div class="menu-item">
                    <img src="https://assets.beanbox.com/blog_images/AB7ud4YSE6nmOX0iGlgA.jpeg" alt="Americano" class="item-image">
                    <div class="item-details">
                        <h4>Americano</h4>
                        <p>Espresso with hot water</p>
                        <div class="item-price">$4.50</div>
                        <button class="add-to-cart-btn" onclick="addToCart('Americano', 4.50, 'fas fa-coffee')">Add to Cart</button>
                    </div>
                </div>
            </div>

            <div class="menu-category">
                <h3 class="category-title">Pancakes</h3>
                <div class="menu-item">
                    <img src=" https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcR6GqWgYnYJXtjCXhADVOOUfXzc9BIslAHk2A&s" alt="Blueberry Pancakes" class="item-image">
                    <div class="item-details">
                        <h4>Blueberry Stack</h4>
                        <p>Fluffy pancakes with fresh blueberries</p>
                        <div class="item-price">$8.50</div>
                        <button class="add-to-cart-btn" onclick="addToCart('Blueberry Stack', 8.50, 'fas fa-layer-group')">Add to Cart</button>
                    </div>
                </div>
                <div class="menu-item">
                    <img src="https://www.allthingsmamma.com/wp-content/uploads/2022/03/Chocolate-Chip-Pancakes-Hero-1-scaled.jpg" alt="Chocolate Chip Pancakes" class="item-image">
                    <div class="item-details">
                        <h4>Chocolate Chip</h4>
                        <p>Classic pancakes with chocolate chips</p>
                        <div class="item-price">$8.95</div>
                        <button class="add-to-cart-btn" onclick="addToCart('Chocolate Chip', 8.95, 'fas fa-layer-group')">Add to Cart</button>
                    </div>
                </div>
                <div class="menu-item">
                    <img src="https://www.mealgarden.com/media/recipe/2017/12/banana-walnut-pancakes-copy.jpeg" alt="Banana Walnut Pancakes" class="item-image">
                    <div class="item-details">
                        <h4>Banana Walnut</h4>
                        <p>Healthy pancakes with banana and walnuts</p>
                        <div class="item-price">$9.25</div>
                        <button class="add-to-cart-btn" onclick="addToCart('Banana Walnut', 9.25, 'fas fa-layer-group')">Add to Cart</button>
                    </div>
                </div>
            </div>

            <div class="menu-category">
                <h3 class="category-title">Smoothies</h3>
                <div class="menu-item">
                    <img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSrgni3w16GqY1VTscLEIHxMGF2ks3eepSMDw&s" alt="Mango Smoothie" class="item-image">
                    <div class="item-details">
                        <h4>Mango Blast</h4>
                        <p>Fresh mango with yogurt</p>
                        <div class="item-price">$6.50</div>
                        <button class="add-to-cart-btn" onclick="addToCart('Mango Blast', 6.50, 'fas fa-blender')">Add to Cart</button>
                    </div>
                </div>
                <div class="menu-item">
                    <img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTe-Q-3UtjcDmI0UOefyjOI-WfBm_mx7iVF1A&s" alt="Berry Smoothie" class="item-image">
                    <div class="item-details">
                        <h4>Berry Mix</h4>
                        <p>Mixed berries with protein powder</p>
                        <div class="item-price">$7.00</div>
                        <button class="add-to-cart-btn" onclick="addToCart('Berry Mix', 7.00, 'fas fa-blender')">Add to Cart</button>
                    </div>
                </div>
                <div class="menu-item">
                    <img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcS0PEHIJATZDdrTZ1y-BLQyNiUNyzFJ0q3kbA&s" alt="Green Smoothie" class="item-image">
                    <div class="item-details">
                        <h4>Green Detox</h4>
                        <p>Spinach, apple, and ginger blend</p>
                        <div class="item-price">$7.25</div>
                        <button class="add-to-cart-btn" onclick="addToCart('Green Detox', 7.25, 'fas fa-blender')">Add to Cart</button>
                    </div>
                </div>
            </div>

            <div class="menu-category">
                <h3 class="category-title">Pastries</h3>
                <div class="menu-item">
                    <img src="https://insanelygoodrecipes.com/wp-content/uploads/2024/12/Chocolate-Almond-Croissants-Recipe-500x500.jpg" alt="Chocolate Croissant" class="item-image">
                    <div class="item-details">
                        <h4>Chocolate Croissant</h4>
                        <p>Buttery croissant with chocolate filling</p>
                        <div class="item-price">$4.25</div>
                        <button class="add-to-cart-btn" onclick="addToCart('Chocolate Croissant', 4.25, 'fas fa-cookie-bite')">Add to Cart</button>
                    </div>
                </div>
                <div class="menu-item">
                    <img src="https://www.foodandwine.com/thmb/dCBqp4GlxvlH0YoWU-KbxmRynFU=/1500x0/filters:no_upscale():max_bytes(150000):strip_icc()/miso-caramel-apple-danish-FT-RECIPE0920-005dcb017b23462383ea77c4549b1a44.jpg" alt="Apple Danish" class="item-image">
                    <div class="item-details">
                        <h4>Apple Danish</h4>
                        <p>Flaky pastry with apple and cinnamon</p>
                        <div class="item-price">$3.95</div>
                        <button class="add-to-cart-btn" onclick="addToCart('Apple Danish', 3.95, 'fas fa-cookie-bite')">Add to Cart</button>
                    </div>
                </div>
                <div class="menu-item">
                    <img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRmzyIVpZsNvGmrW1hHm9_VHNvHtzYKlS9jxQ&s" alt="Cheese Danish" class="item-image">
                    <div class="item-details">
                        <h4>Cheese Danish</h4>
                        <p>Cream cheese filling in pastry</p>
                        <div class="item-price">$4.15</div>
                        <button class="add-to-cart-btn" onclick="addToCart('Cheese Danish', 4.15, 'fas fa-cookie-bite')">Add to Cart</button>
                    </div>
                </div>
            </div>

            <div class="menu-category">
                <h3 class="category-title">Boba Tea</h3>
                <div class="menu-item">
                    <img src="https://assets.epicurious.com/photos/629f98926e3960ec24778116/1:1/w_2560%2Cc_limit/BubbleTea_RECIPE_052522_34811.jpg" alt="Milk Tea" class="item-image">
                    <div class="item-details">
                        <h4>Classic Milk Tea</h4>
                        <p>Traditional milk tea with tapioca pearls</p>
                        <div class="item-price">$5.75</div>
                        <button class="add-to-cart-btn" onclick="addToCart('Classic Milk Tea', 5.75, 'fas fa-glass-martini')">Add to Cart</button>
                    </div>
                </div>
                <div class="menu-item">
                    <img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRN763gY-NW1pSDL5fZr2amD0Wu1zDXui6Z_A&s" alt="Taro Tea" class="item-image">
                    <div class="item-details">
                        <h4>Taro Bubble Tea</h4>
                        <p>Creamy taro flavor with boba</p>
                        <div class="item-price">$6.25</div>
                        <button class="add-to-cart-btn" onclick="addToCart('Taro Bubble Tea', 6.25, 'fas fa-glass-martini')">Add to Cart</button>
                    </div>
                </div>
                <div class="menu-item">
                    <img src="https://myveganminimalist.com/wp-content/uploads/2022/04/Strawberry-Milk-Tea-Boba-11.jpg" alt="Fruit Tea" class="item-image">
                    <div class="item-details">
                        <h4>Fruit Tea</h4>
                        <p>Refreshing fruit tea with popping boba</p>
                        <div class="item-price">$6.00</div>
                        <button class="add-to-cart-btn" onclick="addToCart('Fruit Tea', 6.00, 'fas fa-glass-martini')">Add to Cart</button>
                    </div>
                </div>
            </div>

            <div class="menu-category">
                <h3 class="category-title">Frappuccino</h3>
                <div class="menu-item">
                    <img src=" https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRyQEOhuS2BaaknNcrsgAGSVO--RkSZj_3DKg&s" alt="Caramel Frappuccino" class="item-image">
                    <div class="item-details">
                        <h4>Caramel Frappuccino</h4>
                        <p>Iced coffee with caramel sauce</p>
                        <div class="item-price">$6.95</div>
                        <button class="add-to-cart-btn" onclick="addToCart('Caramel Frappuccino', 6.95, 'fas fa-snowflake')">Add to Cart</button>
                    </div>
                </div>
                <div class="menu-item">
                    <img src="https://parade.com/.image/c_fill,w_1200,h_1200,g_faces:center/MjA5OTg3ODM5MTU1MjUwNTkz/mocha-frappuccino.jpg" alt="Mocha Frappuccino" class="item-image">
                    <div class="item-details">
                        <h4>Mocha Frappuccino</h4>
                        <p>Chocolate and coffee blend with whip</p>
                        <div class="item-price">$7.25</div>
                        <button class="add-to-cart-btn" onclick="addToCart('Mocha Frappuccino', 7.25, 'fas fa-snowflake')">Add to Cart</button>
                    </div>
                </div>
                <div class="menu-item">
                    <img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTpxknqCShx4Nj6S9l6V4RsEPGCzTL8Aa05pA&s" alt="Vanilla Frappuccino" class="item-image">
                    <div class="item-details">
                        <h4>Vanilla Bean</h4>
                        <p>Creamy vanilla frappuccino</p>
                        <div class="item-price">$6.75</div>
                        <button class="add-to-cart-btn" onclick="addToCart('Vanilla Bean', 6.75, 'fas fa-snowflake')">Add to Cart</button>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <section id="contact" class="contact">
        <h2 class="section-title">Contact Us</h2>
        <div class="contact-content">
            <div class="contact-info">
                <div class="contact-item">
                    <i class="fas fa-map-marker-alt"></i>
                    <div>
                        <h4>Address</h4>
                        <p>Madison, Wisconsin, USA.</p>
                    </div>
                </div>
                <div class="contact-item">
                    <i class="fas fa-phone"></i>
                    <div>
                        <h4>Phone</h4>
                        <p>+1 (608) 555-0199</p>
                    </div>
                </div>
                <div class="contact-item">
                    <i class="fas fa-envelope"></i>
                    <div>
                        <h4>Email</h4>
                        <p>info@techcafe.com</p>
                    </div>
                </div>
            </div>
            <div class="map-container">
                <iframe
                    src="https://www.google.com/maps?q=43.0731,-89.4012&z=13&output=embed"
                    width="600"
                    width="100%"
                    height="100%"
                    style="border:0;"
                    allowfullscreen=""
                    loading="lazy">
                </iframe>
            </div>
        </div>
    </section>

    <section id="feedback" class="feedback">
        <h2 class="section-title">Feedback</h2>
        <form class="feedback-form" id="feedbackForm">
            <div class="form-group">
                <label for="name">Name</label>
                <input type="text" id="name" name="name" required>
            </div>
            <div class="form-group">
                <label for="email">Email</label>
                <input type="email" id="email" name="email" required>
            </div>
            <div class="form-group">
                <label for="rating">Rating</label>
                <select id="rating" name="rating" required>
                    <option value="">Select Rating</option>
                    <option value="5">5 - Excellent</option>
                    <option value="4">4 - Very Good</option>
                    <option value="3">3 - Good</option>
                    <option value="2">2 - Fair</option>
                    <option value="1">1 - Poor</option>
                </select>
            </div>
            <div class="form-group">
                <label for="comments">Comments</label>
                <textarea id="comments" name="comments" rows="5" required></textarea>
            </div>
            <button type="submit" class="submit-btn">Submit Feedback</button>
        </form>
    </section>

    <div class="cart-modal" id="cartModal">
        <div class="cart-content">
            <div class="cart-header">
                <h3 class="cart-title">Your Cart</h3>
                <button class="close-cart" onclick="closeCart()">×</button>
            </div>
            <div class="cart-items" id="cartItems">
                </div>
            <div class="cart-total">
                <span class="total-label">Total:</span>
                <span class="total-amount" id="cartTotal">$0.00</span>
            </div>
            <button class="checkout-btn" onclick="checkout()">Proceed to Checkout</button>
        </div>
    </div>

    <script>
        // Cart functionality
        let cart = [];
        
        function addToCart(name, price, icon) {
            const existingItem = cart.find(item => item.name === name);
            
            if (existingItem) {
                existingItem.quantity += 1;
            } else {
                cart.push({
                    name: name,
                    price: price,
                    icon: icon,
                    quantity: 1
                });
            }
            
            updateCartDisplay();
            showAddedToCartAnimation();
        }
        
        function removeFromCart(name) {
            cart = cart.filter(item => item.name !== name);
            updateCartDisplay();
        }
        
        function updateQuantity(name, change) {
            const item = cart.find(item => item.name === name);
            if (item) {
                item.quantity += change;
                if (item.quantity <= 0) {
                    removeFromCart(name);
                } else {
                    updateCartDisplay();
                }
            }
        }
        
        function updateCartDisplay() {
            const cartBadge = document.getElementById('cartBadge');
            const cartItems = document.getElementById('cartItems');
            const cartTotal = document.getElementById('cartTotal');
            
            // Update badge
            const totalItems = cart.reduce((sum, item) => sum + item.quantity, 0);
            cartBadge.textContent = totalItems;
            cartBadge.style.display = totalItems > 0 ? 'flex' : 'none';
            
            // Update cart items
            if (cart.length === 0) {
                cartItems.innerHTML = `
                    <div class="empty-cart">
                        <i class="fas fa-shopping-cart"></i>
                        <p>Your cart is empty</p>
                        <p>Add some delicious items from our menu!</p>
                    </div>
                `;
            } else {
                cartItems.innerHTML = cart.map(item => `
                    <div class="cart-item">
                        <div class="cart-item-image">
                            <i class="${item.icon}"></i>
                        </div>
                        <div class="cart-item-details">
                            <div class="cart-item-name">${item.name}</div>
                            <div class="cart-item-price">$${item.price.toFixed(2)} each</div>
                        </div>
                        <div class="cart-item-controls">
                            <button class="quantity-btn" onclick="updateQuantity('${item.name}', -1)">-</button>
                            <span class="quantity-display">${item.quantity}</span>
                            <button class="quantity-btn" onclick="updateQuantity('${item.name}', 1)">+</button>
                            <button class="remove-btn" onclick="removeFromCart('${item.name}')">
                                <i class="fas fa-trash"></i>
                            </button>
                        </div>
                    </div>
                `).join('');
            }
            
            // Update total
            const total = cart.reduce((sum, item) => sum + (item.price * item.quantity), 0);
            cartTotal.textContent = `$${total.toFixed(2)}`;
        }
        
        function showCart() {
            document.getElementById('cartModal').style.display = 'flex';
        }
        
        function closeCart() {
            document.getElementById('cartModal').style.display = 'none';
        }
        
        function showAddedToCartAnimation() {
            const cartIcon = document.getElementById('cartIcon');
            cartIcon.style.transform = 'scale(1.2)';
            cartIcon.style.transition = 'transform 0.2s ease';
            
            setTimeout(() => {
                cartIcon.style.transform = 'scale(1)';
            }, 200);
        }
        
        function checkout() {
            if (cart.length === 0) {
                alert('Your cart is empty!');
                return;
            }
            
            const total = cart.reduce((sum, item) => sum + (item.price * item.quantity), 0);
            const itemCount = cart.reduce((sum, item) => sum + item.quantity, 0);
            
            alert(`🎉 Thank you for your order!\n\nOrder Summary:\n${itemCount} items\nTotal: $${total.toFixed(2)}\n\nYour delicious food will be prepared shortly!`);
            
            // Clear cart after checkout
            cart = [];
            updateCartDisplay();
            closeCart();
        }

        // Smooth scrolling for navigation links
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                const target = document.querySelector(this.getAttribute('href'));
                if (target) {
                    target.scrollIntoView({
                        behavior: 'smooth',
                        block: 'start'
                    });
                }
            });
        });

        // Navbar background on scroll
        window.addEventListener('scroll', () => {
            const nav = document.querySelector('nav');
            if (window.scrollY > 100) {
                nav.style.background = 'rgba(108, 99, 152, 0.98)';
            } else {
                nav.style.background = 'rgba(108, 99, 152, 0.95)';
            }
        });

        // Form submission
        document.getElementById('feedbackForm').addEventListener('submit', function(e) {
            e.preventDefault();
            
            const formData = new FormData(this);
            const data = Object.fromEntries(formData);
            
            // Simulate form submission
            alert(`Thank you for your feedback, ${data.name}! We appreciate your ${data.rating}-star rating.`);
            
            // Reset form
            this.reset();
        });

        // Add fade-in animation on scroll
        const observerOptions = {
            threshold: 0.1,
            rootMargin: '0px 0px -50px 0px'
        };

        const observer = new IntersectionObserver((entries) => {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    entry.target.classList.add('fade-in');
                }
            });
        }, observerOptions);

        // Observe all sections and menu categories
        document.querySelectorAll('section, .menu-category').forEach(el => {
            observer.observe(el);
        });

        // Mobile menu toggle
        const mobileMenu = document.querySelector('.mobile-menu');
        const navLinks = document.querySelector('.nav-links');
        const navIcons = document.querySelector('.nav-icons');

        mobileMenu.addEventListener('click', () => {
            navLinks.style.display = navLinks.style.display === 'flex' ? 'none' : 'flex';
            navIcons.style.display = navIcons.style.display === 'flex' ? 'none' : 'flex';
        });

        // Add hover effects for menu items
        document.querySelectorAll('.menu-item').forEach(item => {
            item.addEventListener('mouseenter', function() {
                this.style.transform = 'translateX(10px)';
                this.style.transition = 'transform 0.3s ease';
            });
            
            item.addEventListener('mouseleave', function() {
                this.style.transform = 'translateX(0)';
            });
        });

        // Add click effects for navigation icons
        document.getElementById('searchIcon').addEventListener('click', function() {
            alert('🔍 Search functionality coming soon! You can search for your favorite drinks and food items.');
        });

        document.getElementById('loginIcon').addEventListener('click', function() {
            alert('👤 Login feature coming soon! Create an account to save your favorite orders.');
        });

        document.getElementById('cartIcon').addEventListener('click', function() {
            showCart();
        });

        // Parallax effect for hero section
        window.addEventListener('scroll', () => {
            const scrolled = window.pageYOffset;
            const hero = document.querySelector('.hero');
            const rate = scrolled * -0.5;
            
            if (hero) {
                hero.style.transform = `translateY(${rate}px)`;
            }
        });

        // Dynamic pricing hover effect
        document.querySelectorAll('.item-price').forEach(price => {
            price.addEventListener('mouseenter', function() {
                this.style.transform = 'scale(1.1)';
                this.style.transition = 'transform 0.2s ease';
            });
            
            price.addEventListener('mouseleave', function() {
                this.style.transform = 'scale(1)';
            });
        });

        // Add loading animation for images
        document.querySelectorAll('.item-image, .about-image').forEach(img => {
            img.style.opacity = '0';
            img.style.animation = 'fadeIn 1s ease forwards';
        });

        // Custom CSS animation for images
        const style = document.createElement('style');
        style.textContent = `
            @keyframes fadeIn {
                to {
                    opacity: 1;
                }
            }
            
            .menu-category:nth-child(odd) {
                animation-delay: 0.1s;
            }
            
            .menu-category:nth-child(even) {
                animation-delay: 0.2s;
            }
            
            @media (max-width: 768px) {
                .nav-icons {
                    flex-direction: row;
                    justify-content: center;
                }
                
                .nav-links, .nav-icons {
                    position: absolute;
                    top: 100%;
                    left: 0;
                    right: 0;
                    background: rgba(108, 99, 152, 0.98);
                    flex-direction: column;
                    padding: 1rem;
                    gap: 1rem;
                    display: none;
                }
                
                .nav-links.active, .nav-icons.active {
                    display: flex;
                }
            }
        `;
        document.head.appendChild(style);
    </script>
</body>
</html>
