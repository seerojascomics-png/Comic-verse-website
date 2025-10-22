<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ComicVerse - Your Ultimate Comic Destination</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        :root {
            --primary: #ff3e3e;
            --secondary: #3a3a8c;
            --accent: #ffcc00;
            --dark: #1a1a2e;
            --light: #f8f9fa;
            --text: #333333;
        }

        body {
            background-color: var(--light);
            color: var(--text);
            overflow-x: hidden;
        }

        /* Header Styles */
        header {
            background-color: var(--dark);
            padding: 1rem 2rem;
            position: sticky;
            top: 0;
            z-index: 100;
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
        }

        .header-container {
            display: flex;
            justify-content: space-between;
            align-items: center;
            max-width: 1200px;
            margin: 0 auto;
        }

        .logo {
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .logo h1 {
            color: var(--primary);
            font-size: 1.8rem;
            font-weight: 800;
            letter-spacing: 1px;
            text-transform: uppercase;
        }

        .logo span {
            color: var(--accent);
        }

        .logo i {
            font-size: 2rem;
            color: var(--accent);
        }

        nav ul {
            display: flex;
            list-style: none;
            gap: 2rem;
        }

        nav a {
            color: white;
            text-decoration: none;
            font-weight: 600;
            font-size: 1.1rem;
            transition: color 0.3s;
            position: relative;
        }

        nav a:hover {
            color: var(--accent);
        }

        nav a::after {
            content: '';
            position: absolute;
            width: 0;
            height: 3px;
            bottom: -5px;
            left: 0;
            background-color: var(--accent);
            transition: width 0.3s;
        }

        nav a:hover::after {
            width: 100%;
        }

        .auth-buttons {
            display: flex;
            gap: 1rem;
        }

        .btn {
            padding: 0.6rem 1.2rem;
            border-radius: 4px;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s;
            border: none;
        }

        .btn-primary {
            background-color: var(--primary);
            color: white;
        }

        .btn-secondary {
            background-color: transparent;
            color: white;
            border: 2px solid var(--accent);
        }

        .btn:hover {
            transform: translateY(-3px);
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.2);
        }

        /* Hero Section */
        .hero {
            background: linear-gradient(rgba(26, 26, 46, 0.8), rgba(26, 26, 46, 0.9)), url('https://images.unsplash.com/photo-1620336655055-bd87b7d8d7b8?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=1470&q=80');
            background-size: cover;
            background-position: center;
            color: white;
            padding: 6rem 2rem;
            text-align: center;
        }

        .hero-content {
            max-width: 800px;
            margin: 0 auto;
        }

        .hero h2 {
            font-size: 3.5rem;
            margin-bottom: 1.5rem;
            text-shadow: 2px 2px 8px rgba(0, 0, 0, 0.5);
        }

        .hero p {
            font-size: 1.2rem;
            margin-bottom: 2rem;
            line-height: 1.6;
        }

        .hero-buttons {
            display: flex;
            justify-content: center;
            gap: 1rem;
            margin-top: 2rem;
        }

        /* Featured Comics */
        .section-title {
            text-align: center;
            margin: 3rem 0 2rem;
            position: relative;
        }

        .section-title h2 {
            font-size: 2.5rem;
            color: var(--dark);
            display: inline-block;
            position: relative;
        }

        .section-title h2::after {
            content: '';
            position: absolute;
            width: 70%;
            height: 4px;
            background-color: var(--primary);
            bottom: -10px;
            left: 15%;
        }

        .comics-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
            gap: 2rem;
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 2rem;
        }

        .comic-card {
            background: white;
            border-radius: 8px;
            overflow: hidden;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
            transition: transform 0.3s, box-shadow 0.3s;
        }

        .comic-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 15px 30px rgba(0, 0, 0, 0.2);
        }

        .comic-cover {
            height: 320px;
            overflow: hidden;
        }

        .comic-cover img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: transform 0.5s;
        }

        .comic-card:hover .comic-cover img {
            transform: scale(1.1);
        }

        .comic-info {
            padding: 1.5rem;
        }

        .comic-info h3 {
            font-size: 1.3rem;
            margin-bottom: 0.5rem;
            color: var(--dark);
        }

        .comic-meta {
            display: flex;
            justify-content: space-between;
            color: #666;
            font-size: 0.9rem;
            margin-bottom: 1rem;
        }

        .comic-price {
            font-weight: bold;
            color: var(--primary);
            font-size: 1.2rem;
        }

        /* Categories Section */
        .categories {
            background-color: var(--dark);
            padding: 4rem 2rem;
            margin-top: 4rem;
        }

        .categories h2 {
            color: white;
        }

        .categories h2::after {
            background-color: var(--accent);
        }

        .categories-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
            gap: 1.5rem;
            max-width: 1200px;
            margin: 0 auto;
        }

        .category-card {
            background: rgba(255, 255, 255, 0.1);
            border-radius: 8px;
            padding: 2rem 1rem;
            text-align: center;
            color: white;
            transition: all 0.3s;
            cursor: pointer;
        }

        .category-card:hover {
            background: var(--primary);
            transform: translateY(-5px);
        }

        .category-card i {
            font-size: 2.5rem;
            margin-bottom: 1rem;
            color: var(--accent);
        }

        .category-card h3 {
            font-size: 1.2rem;
        }

        /* Newsletter */
        .newsletter {
            background: linear-gradient(to right, var(--primary), var(--secondary));
            padding: 4rem 2rem;
            text-align: center;
            color: white;
        }

        .newsletter-content {
            max-width: 600px;
            margin: 0 auto;
        }

        .newsletter h2 {
            font-size: 2.2rem;
            margin-bottom: 1rem;
        }

        .newsletter p {
            margin-bottom: 2rem;
            font-size: 1.1rem;
        }

        .newsletter-form {
            display: flex;
            max-width: 500px;
            margin: 0 auto;
        }

        .newsletter-form input {
            flex: 1;
            padding: 0.8rem 1rem;
            border: none;
            border-radius: 4px 0 0 4px;
            font-size: 1rem;
        }

        .newsletter-form button {
            background: var(--accent);
            color: var(--dark);
            border: none;
            padding: 0 1.5rem;
            border-radius: 0 4px 4px 0;
            font-weight: bold;
            cursor: pointer;
            transition: background 0.3s;
        }

        .newsletter-form button:hover {
            background: #ffd700;
        }

        /* Footer */
        footer {
            background-color: var(--dark);
            color: white;
            padding: 4rem 2rem 2rem;
        }

        .footer-container {
            max-width: 1200px;
            margin: 0 auto;
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 2rem;
        }

        .footer-column h3 {
            color: var(--accent);
            margin-bottom: 1.5rem;
            font-size: 1.3rem;
        }

        .footer-column ul {
            list-style: none;
        }

        .footer-column ul li {
            margin-bottom: 0.8rem;
        }

        .footer-column a {
            color: #ccc;
            text-decoration: none;
            transition: color 0.3s;
        }

        .footer-column a:hover {
            color: var(--accent);
        }

        .social-icons {
            display: flex;
            gap: 1rem;
            margin-top: 1.5rem;
        }

        .social-icons a {
            display: flex;
            align-items: center;
            justify-content: center;
            width: 40px;
            height: 40px;
            background: rgba(255, 255, 255, 0.1);
            border-radius: 50%;
            transition: background 0.3s;
        }

        .social-icons a:hover {
            background: var(--primary);
        }

        .copyright {
            text-align: center;
            margin-top: 3rem;
            padding-top: 2rem;
            border-top: 1px solid rgba(255, 255, 255, 0.1);
            color: #aaa;
            font-size: 0.9rem;
        }

        /* Responsive Design */
        @media (max-width: 768px) {
            .header-container {
                flex-direction: column;
                gap: 1rem;
            }

            nav ul {
                gap: 1rem;
            }

            .hero h2 {
                font-size: 2.5rem;
            }

            .hero-buttons {
                flex-direction: column;
                align-items: center;
            }

            .newsletter-form {
                flex-direction: column;
                gap: 1rem;
            }

            .newsletter-form input,
            .newsletter-form button {
                width: 100%;
                border-radius: 4px;
            }
        }
    </style>
</head>
<body>
    <!-- Header -->
    <header>
        <div class="header-container">
            <div class="logo">
                <i class="fas fa-mask"></i>
                <h1>Comic<span>Verse</span></h1>
            </div>
            <nav>
                <ul>
                    <li><a href="#">Home</a></li>
                    <li><a href="#">Comics</a></li>
                    <li><a href="#">Characters</a></li>
                    <li><a href="#">Collections</a></li>
                    <li><a href="#">News</a></li>
                </ul>
            </nav>
            <div class="auth-buttons">
                <button class="btn btn-secondary">Sign In</button>
                <button class="btn btn-primary">Sign Up</button>
            </div>
        </div>
    </header>

    <!-- Hero Section -->
    <section class="hero">
        <div class="hero-content">
            <h2>Unleash Your Inner Hero</h2>
            <p>Discover the most extensive collection of comic books, graphic novels, and manga. From timeless classics to the latest releases, dive into worlds of adventure, mystery, and imagination.</p>
            <div class="hero-buttons">
                <button class="btn btn-primary">Explore Comics</button>
                <button class="btn btn-secondary">Latest Releases</button>
            </div>
        </div>
    </section>

    <!-- Featured Comics -->
    <section class="featured-comics">
        <div class="section-title">
            <h2>Featured Comics</h2>
        </div>
        <div class="comics-grid">
            <!-- Comic 1 -->
            <div class="comic-card">
                <div class="comic-cover">
                    <img src="https://images.unsplash.com/photo-1635805737707-575885ab0820?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=687&q=80" alt="Comic Cover">
                </div>
                <div class="comic-info">
                    <h3>The Last Guardian</h3>
                    <div class="comic-meta">
                        <span>Issue #245</span>
                        <span>Action</span>
                    </div>
                    <p>The epic conclusion to the Guardian saga as our hero faces their greatest challenge yet.</p>
                    <div class="comic-price">$4.99</div>
                </div>
            </div>

            <!-- Comic 2 -->
            <div class="comic-card">
                <div class="comic-cover">
                    <img src="https://images.unsplash.com/photo-1628155930542-2c1c6d8e3b6a?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=1074&q=80" alt="Comic Cover">
                </div>
                <div class="comic-info">
                    <h3>Shadow Syndicate</h3>
                    <div class="comic-meta">
                        <span>Issue #12</span>
                        <span>Crime</span>
                    </div>
                    <p>A gritty tale of underworld power struggles and moral ambiguity.</p>
                    <div class="comic-price">$3.99</div>
                </div>
            </div>

            <!-- Comic 3 -->
            <div class="comic-card">
                <div class="comic-cover">
                    <img src="https://images.unsplash.com/photo-1634017839464-5c339ebe3cb4?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=735&q=80" alt="Comic Cover">
                </div>
                <div class="comic-info">
                    <h3>Cosmic Wanderers</h3>
                    <div class="comic-meta">
                        <span>Issue #78</span>
                        <span>Sci-Fi</span>
                    </div>
                    <p>Intergalactic adventures beyond the known universe.</p>
                    <div class="comic-price">$4.49</div>
                </div>
            </div>

            <!-- Comic 4 -->
            <div class="comic-card">
                <div class="comic-cover">
                    <img src="https://images.unsplash.com/photo-1578662996442-48f60103fc96?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=1470&q=80" alt="Comic Cover">
                </div>
                <div class="comic-info">
                    <h3>Mythos Reborn</h3>
                    <div class="comic-meta">
                        <span>Issue #34</span>
                        <span>Fantasy</span>
                    </div>
                    <p>Ancient legends awaken in the modern world.</p>
                    <div class="comic-price">$5.99</div>
                </div>
            </div>
        </div>
    </section>

    <!-- Categories Section -->
    <section class="categories">
        <div class="section-title">
            <h2>Explore Categories</h2>
        </div>
        <div class="categories-grid">
            <div class="category-card">
                <i class="fas fa-user-ninja"></i>
                <h3>Superhero</h3>
            </div>
            <div class="category-card">
                <i class="fas fa-robot"></i>
                <h3>Sci-Fi</h3>
            </div>
            <div class="category-card">
                <i class="fas fa-dragon"></i>
                <h3>Fantasy</h3>
            </div>
            <div class="category-card">
                <i class="fas fa-mask"></i>
                <h3>Manga</h3>
            </div>
            <div class="category-card">
                <i class="fas fa-skull"></i>
                <h3>Horror</h3>
            </div>
            <div class="category-card">
                <i class="fas fa-user-secret"></i>
                <h3>Mystery</h3>
            </div>
        </div>
    </section>

    <!-- Newsletter -->
    <section class="newsletter">
        <div class="newsletter-content">
            <h2>Stay Updated</h2>
            <p>Subscribe to our newsletter and never miss a new release or exclusive offer.</p>
            <form class="newsletter-form">
                <input type="email" placeholder="Your email address">
                <button type="submit">Subscribe</button>
            </form>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <div class="footer-container">
            <div class="footer-column">
                <h3>ComicVerse</h3>
                <p>Your ultimate destination for comic books, graphic novels, and manga from all universes.</p>
                <div class="social-icons">
                    <a href="#"><i class="fab fa-facebook-f"></i></a>
                    <a href="#"><i class="fab fa-twitter"></i></a>
                    <a href="#"><i class="fab fa-instagram"></i></a>
                    <a href="#"><i class="fab fa-youtube"></i></a>
                </div>
            </div>
            <div class="footer-column">
                <h3>Explore</h3>
                <ul>
                    <li><a href="#">All Comics</a></li>
                    <li><a href="#">New Releases</a></li>
                    <li><a href="#">Best Sellers</a></li>
                    <li><a href="#">Upcoming</a></li>
                    <li><a href="#">Sales & Deals</a></li>
                </ul>
            </div>
            <div class="footer-column">
                <h3>Account</h3>
                <ul>
                    <li><a href="#">My Account</a></li>
                    <li><a href="#">My Collection</a></li>
                    <li><a href="#">Wishlist</a></li>
                    <li><a href="#">Order History</a></li>
                    <li><a href="#">Subscriptions</a></li>
                </ul>
            </div>
            <div class="footer-column">
                <h3>Support</h3>
                <ul>
                    <li><a href="#">Help Center</a></li>
                    <li><a href="#">Contact Us</a></li>
                    <li><a href="#">Shipping Info</a></li>
                    <li><a href="#">Returns</a></li>
                    <li><a href="#">Privacy Policy</a></li>
                </ul>
            </div>
        </div>
        <div class="copyright">
            <p>&copy; 2023 ComicVerse. All rights reserved.</p>
        </div>
    </footer>

    <script>
        // Simple script for newsletter form submission
        document.querySelector('.newsletter-form').addEventListener('submit', function(e) {
            e.preventDefault();
            const email = this.querySelector('input').value;
            if(email) {
                alert(`Thank you for subscribing with ${email}! You'll receive our latest updates soon.`);
                this.querySelector('input').value = '';
            }
        });

        // Add hover effect to comic cards
        const comicCards = document.querySelectorAll('.comic-card');
        comicCards.forEach(card => {
            card.addEventListener('mouseenter', () => {
                card.style.transform = 'translateY(-10px)';
            });
            card.addEventListener('mouseleave', () => {
                card.style.transform = 'translateY(0)';
            });
        });
    </script>
</body>
</html>
