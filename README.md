<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Breezy - The Simple Marketplace</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        :root {
            --primary: #4f46e5;
            --primary-light: #818cf8;
            --secondary: #10b981;
            --text: #1f2937;
            --text-light: #6b7280;
            --background: #f8fafc;
            --white: #ffffff;
            --border: #e5e7eb;
            --shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.1);
        }

        body {
            background-color: var(--background);
            color: var(--text);
            line-height: 1.6;
        }

        /* Header & Navigation */
        header {
            background: var(--white);
            box-shadow: var(--shadow);
            position: sticky;
            top: 0;
            z-index: 100;
        }

        .navbar {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 1rem 5%;
            max-width: 1400px;
            margin: 0 auto;
        }

        .logo {
            font-size: 1.8rem;
            font-weight: 700;
            color: var(--primary);
            display: flex;
            align-items: center;
            gap: 0.5rem;
        }

        .logo-icon {
            font-size: 2rem;
        }

        .nav-links {
            display: flex;
            gap: 2rem;
        }

        .nav-links a {
            text-decoration: none;
            color: var(--text);
            font-weight: 500;
            transition: color 0.3s;
        }

        .nav-links a:hover {
            color: var(--primary);
        }

        .nav-actions {
            display: flex;
            gap: 1rem;
            align-items: center;
        }

        .btn {
            padding: 0.6rem 1.5rem;
            border-radius: 8px;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s;
            border: none;
            font-size: 0.9rem;
        }

        .btn-primary {
            background: var(--primary);
            color: var(--white);
        }

        .btn-primary:hover {
            background: var(--primary-light);
            transform: translateY(-2px);
        }

        .btn-outline {
            background: transparent;
            border: 2px solid var(--primary);
            color: var(--primary);
        }

        .btn-outline:hover {
            background: var(--primary);
            color: var(--white);
        }

        /* Hero Section */
        .hero {
            padding: 4rem 5%;
            text-align: center;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: var(--white);
        }

        .hero h1 {
            font-size: 3rem;
            margin-bottom: 1rem;
            font-weight: 700;
        }

        .hero p {
            font-size: 1.2rem;
            max-width: 600px;
            margin: 0 auto 2rem;
            opacity: 0.9;
        }

        .search-bar {
            max-width: 600px;
            margin: 0 auto;
            display: flex;
            background: var(--white);
            border-radius: 50px;
            overflow: hidden;
            box-shadow: var(--shadow);
        }

        .search-bar input {
            flex: 1;
            padding: 1rem 1.5rem;
            border: none;
            outline: none;
            font-size: 1rem;
        }

        .search-bar button {
            background: var(--primary);
            color: var(--white);
            border: none;
            padding: 0 2rem;
            cursor: pointer;
            font-weight: 600;
        }

        /* Categories */
        .categories {
            padding: 4rem 5%;
            max-width: 1200px;
            margin: 0 auto;
        }

        .section-title {
            text-align: center;
            margin-bottom: 3rem;
            font-size: 2rem;
            color: var(--text);
        }

        .category-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(150px, 1fr));
            gap: 1.5rem;
        }

        .category-card {
            background: var(--white);
            border-radius: 12px;
            padding: 1.5rem 1rem;
            text-align: center;
            box-shadow: var(--shadow);
            transition: transform 0.3s;
            cursor: pointer;
        }

        .category-card:hover {
            transform: translateY(-5px);
        }

        .category-icon {
            font-size: 2rem;
            margin-bottom: 0.5rem;
            color: var(--primary);
        }

        /* How It Works */
        .how-it-works {
            padding: 4rem 5%;
            background: var(--white);
        }

        .steps {
            display: flex;
            justify-content: space-between;
            max-width: 1000px;
            margin: 0 auto;
            gap: 2rem;
        }

        .step {
            flex: 1;
            text-align: center;
            padding: 2rem 1rem;
        }

        .step-number {
            width: 50px;
            height: 50px;
            background: var(--primary);
            color: var(--white);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            margin: 0 auto 1rem;
            font-weight: 700;
            font-size: 1.2rem;
        }

        /* Listings */
        .featured-listings {
            padding: 4rem 5%;
            max-width: 1400px;
            margin: 0 auto;
        }

        .listing-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
            gap: 2rem;
        }

        .listing-card {
            background: var(--white);
            border-radius: 12px;
            overflow: hidden;
            box-shadow: var(--shadow);
            transition: transform 0.3s;
        }

        .listing-card:hover {
            transform: translateY(-5px);
        }

        .listing-image {
            height: 200px;
            background: #ddd;
            position: relative;
        }

        .listing-badge {
            position: absolute;
            top: 10px;
            left: 10px;
            background: var(--secondary);
            color: var(--white);
            padding: 0.3rem 0.8rem;
            border-radius: 20px;
            font-size: 0.8rem;
            font-weight: 600;
        }

        .listing-details {
            padding: 1.5rem;
        }

        .listing-price {
            font-size: 1.3rem;
            font-weight: 700;
            color: var(--primary);
            margin-bottom: 0.5rem;
        }

        .listing-title {
            font-weight: 600;
            margin-bottom: 0.5rem;
        }

        .listing-location {
            color: var(--text-light);
            font-size: 0.9rem;
            display: flex;
            align-items: center;
            gap: 0.3rem;
            margin-bottom: 1rem;
        }

        .seller-info {
            display: flex;
            align-items: center;
            gap: 0.5rem;
            padding-top: 1rem;
            border-top: 1px solid var(--border);
        }

        .seller-avatar {
            width: 30px;
            height: 30px;
            border-radius: 50%;
            background: var(--primary-light);
        }

        .seller-rating {
            color: #f59e0b;
            font-size: 0.9rem;
        }

        /* Safety Section */
        .safety {
            padding: 4rem 5%;
            background: var(--white);
            text-align: center;
        }

        .safety-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 2rem;
            max-width: 1000px;
            margin: 2rem auto 0;
        }

        .safety-item {
            padding: 2rem 1rem;
        }

        .safety-icon {
            font-size: 2.5rem;
            margin-bottom: 1rem;
            color: var(--primary);
        }

        /* Footer */
        footer {
            background: var(--text);
            color: var(--white);
            padding: 3rem 5% 2rem;
        }

        .footer-content {
            max-width: 1200px;
            margin: 0 auto;
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 2rem;
        }

        .footer-column h3 {
            margin-bottom: 1.5rem;
            font-size: 1.2rem;
        }

        .footer-links {
            list-style: none;
        }

        .footer-links li {
            margin-bottom: 0.8rem;
        }

        .footer-links a {
            color: #d1d5db;
            text-decoration: none;
            transition: color 0.3s;
        }

        .footer-links a:hover {
            color: var(--white);
        }

        .copyright {
            text-align: center;
            margin-top: 3rem;
            padding-top: 1.5rem;
            border-top: 1px solid #374151;
            color: #9ca3af;
            font-size: 0.9rem;
        }

        /* Mobile Responsiveness */
        @media (max-width: 768px) {
            .nav-links {
                display: none;
            }

            .hero h1 {
                font-size: 2.2rem;
            }

            .steps {
                flex-direction: column;
            }

            .search-bar {
                flex-direction: column;
                border-radius: 12px;
            }

            .search-bar input, .search-bar button {
                width: 100%;
                border-radius: 0;
                padding: 1rem;
            }
        }
    </style>
</head>
<body>
    <!-- Header -->
    <header>
        <nav class="navbar">
            <div class="logo">
                <span class="logo-icon">🌬️</span>
                Breezy
            </div>
            <div class="nav-links">
                <a href="#">Explore</a>
                <a href="#">Categories</a>
                <a href="#">How It Works</a>
                <a href="#">Safety</a>
            </div>
            <div class="nav-actions">
                <button class="btn btn-outline">Log In</button>
                <button class="btn btn-primary">Sell Now</button>
            </div>
        </nav>
    </header>

    <!-- Hero Section -->
    <section class="hero">
        <h1>Buy & Sell, Made Simple</h1>
        <p>The friendly marketplace where everyone wins. List your items in minutes, find great deals, and trade with confidence.</p>
        <div class="search-bar">
            <input type="text" placeholder="What are you looking for?">
            <button>Search</button>
        </div>
    </section>

    <!-- Categories -->
    <section class="categories">
        <h2 class="section-title">Popular Categories</h2>
        <div class="category-grid">
            <div class="category-card">
                <div class="category-icon">📱</div>
                <h3>Phones</h3>
            </div>
            <div class="category-card">
                <div class="category-icon">💻</div>
                <h3>Electronics</h3>
            </div>
            <div class="category-card">
                <div class="category-icon">🚗</div>
                <h3>Vehicles</h3>
            </div>
            <div class="category-card">
                <div class="category-icon">🏠</div>
                <h3>Property</h3>
            </div>
            <div class="category-card">
                <div class="category-icon">👕</div>
                <h3>Fashion</h3>
            </div>
            <div class="category-card">
                <div class="category-icon">🛋️</div>
                <h3>Home & Garden</h3>
            </div>
            <div class="category-card">
                <div class="category-icon">🎮</div>
                <h3>Hobbies</h3>
            </div>
            <div class="category-card">
                <div class="category-icon">🐾</div>
                <h3>Pets</h3>
            </div>
        </div>
    </section>

    <!-- How It Works -->
    <section class="how-it-works">
        <h2 class="section-title">How Breezy Works</h2>
        <div class="steps">
            <div class="step">
                <div class="step-number">1</div>
                <h3>List in Minutes</h3>
                <p>Take a photo and our AI helps create your listing with smart suggestions.</p>
            </div>
            <div class="step">
                <div class="step-number">2</div>
                <h3>Connect Safely</h3>
                <p>Chat with verified buyers and sellers with our safe meeting suggestions.</p>
            </div>
            <div class="step">
                <div class="step-number">3</div>
                <h3>Make the Deal</h3>
                <p>Meet up or ship with confidence. Your satisfaction is guaranteed.</p>
            </div>
        </div>
    </section>

    <!-- Featured Listings -->
    <section class="featured-listings">
        <h2 class="section-title">Trending Near You</h2>
        <div class="listing-grid">
            <!-- Listing 1 -->
            <div class="listing-card">
                <div class="listing-image">
                    <div class="listing-badge">Like New</div>
                </div>
                <div class="listing-details">
                    <div class="listing-price">$450</div>
                    <h3 class="listing-title">iPhone 13 Pro - 128GB</h3>
                    <div class="listing-location">📍 2.3 km away</div>
                    <div class="seller-info">
                        <div class="seller-avatar"></div>
                        <div>
                            <div>Alex M.</div>
                            <div class="seller-rating">★★★★★ (24)</div>
                        </div>
                    </div>
                </div>
            </div>

            <!-- Listing 2 -->
            <div class="listing-card">
                <div class="listing-image">
                    <div class="listing-badge">Gently Used</div>
                </div>
                <div class="listing-details">
                    <div class="listing-price">$120</div>
                    <h3 class="listing-title">Nike Air Max Sneakers</h3>
                    <div class="listing-location">📍 1.7 km away</div>
                    <div class="seller-info">
                        <div class="seller-avatar"></div>
                        <div>
                            <div>Sarah T.</div>
                            <div class="seller-rating">★★★★☆ (18)</div>
                        </div>
                    </div>
                </div>
            </div>

            <!-- Listing 3 -->
            <div class="listing-card">
                <div class="listing-image">
                    <div class="listing-badge">Well-Loved</div>
                </div>
                <div class="listing-details">
                    <div class="listing-price">$35</div>
                    <h3 class="listing-title">Vintage Coffee Table</h3>
                    <div class="listing-location">📍 3.1 km away</div>
                    <div class="seller-info">
                        <div class="seller-avatar"></div>
                        <div>
                            <div>James K.</div>
                            <div class="seller-rating">★★★★★ (32)</div>
                        </div>
                    </div>
                </div>
            </div>

            <!-- Listing 4 -->
            <div class="listing-card">
                <div class="listing-image">
                    <div class="listing-badge">Like New</div>
                </div>
                <div class="listing-details">
                    <div class="listing-price">$280</div>
                    <h3 class="listing-title">Canon DSLR Camera</h3>
                    <div class="listing-location">📍 4.5 km away</div>
                    <div class="seller-info">
                        <div class="seller-avatar"></div>
                        <div>
                            <div>Maria L.</div>
                            <div class="seller-rating">★★★★★ (41)</div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Safety Section -->
    <section class="safety">
        <h2 class="section-title">Trade with Confidence</h2>
        <p>Your safety is our priority. We've built features to protect every transaction.</p>
        <div class="safety-grid">
            <div class="safety-item">
                <div class="safety-icon">✅</div>
                <h3>Verified Profiles</h3>
                <p>Check seller ratings and verification badges before trading.</p>
            </div>
            <div class="safety-item">
                <div class="safety-icon">💬</div>
                <h3>Safe Chat</h3>
                <p>In-app messaging with smart suggestions for safe meeting spots.</p>
            </div>
            <div class="safety-item">
                <div class="safety-icon">🛡️</div>
                <h3>Community Protection</h3>
                <p>Report suspicious activity and help keep our community safe.</p>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <div class="footer-content">
            <div class="footer-column">
                <h3>Breezy</h3>
                <ul class="footer-links">
                    <li><a href="#">About Us</a></li>
                    <li><a href="#">Careers</a></li>
                    <li><a href="#">Press</a></li>
                    <li><a href="#">Blog</a></li>
                </ul>
            </div>
            <div class="footer-column">
                <h3>Help & Support</h3>
                <ul class="footer-links">
                    <li><a href="#">Help Center</a></li>
                    <li><a href="#">Safety Tips</a></li>
                    <li><a href="#">Community Guidelines</a></li>
                    <li><a href="#">Contact Us</a></li>
                </ul>
            </div>
            <div class="footer-column">
                <h3>For Businesses</h3>
                <ul class="footer-links">
                    <li><a href="#">Business Center</a></li>
                    <li><a href="#">Advertising</a></li>
                    <li><a href="#">Breezy for Merchants</a></li>
                </ul>
            </div>
            <div class="footer-column">
                <h3>Download Our App</h3>
                <ul class="footer-links">
                    <li><a href="#">iOS App</a></li>
                    <li><a href="#">Android App</a></li>
                </ul>
            </div>
        </div>
        <div class="copyright">
            &copy; 2023 Breezy Marketplace. All rights reserved.
        </div>
    </footer>

    <script>
        // Simple interactive elements
        document.addEventListener('DOMContentLoaded', function() {
            // Add hover effects to cards
            const cards = document.querySelectorAll('.category-card, .listing-card');
            cards.forEach(card => {
                card.addEventListener('mouseenter', function() {
                    this.style.transform = 'translateY(-5px)';
                });
                card.addEventListener('mouseleave', function() {
                    this.style.transform = 'translateY(0)';
                });
            });

            // Search functionality
            const searchButton = document.querySelector('.search-bar button');
            const searchInput = document.querySelector('.search-bar input');
            
            searchButton.addEventListener('click', function() {
                if(searchInput.value.trim() !== '') {
                    alert(`Searching for: "${searchInput.value}" - This would show relevant results in a real application.`);
                }
            });

            searchInput.addEventListener('keypress', function(e) {
                if(e.key === 'Enter') {
                    searchButton.click();
                }
            });

            // Sell Now button
            const sellButton = document.querySelector('.btn-primary');
            sellButton.addEventListener('click', function() {
                alert("Welcome to our 5-step selling wizard! This would guide you through creating a listing in a real application.");
            });
        });
    </script>
</body>
</html>
