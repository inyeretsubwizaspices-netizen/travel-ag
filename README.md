```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>SkyWay Travel Agency</title>
    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; font-family: Arial, sans-serif; }
        body { background: #f7f7f7; color: #333; }
        header { background: #0a6cff; color: white; padding: 20px; display: flex; justify-content: space-between; align-items: center; }
        header nav a { margin-left: 15px; color: white; text-decoration: none; font-weight: bold; }
        .hero { background: url("https://images.unsplash.com/photo-1507525428034-b723cf961d3e") center/cover; color: white; padding: 120px 20px; text-align: center; }
        .hero button { margin-top: 15px; padding: 10px 20px; background: white; border: none; cursor: pointer; font-size: 16px; }
        section { padding: 50px 20px; }
        .grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(250px, 1fr)); gap: 20px; }
        .card, .package { background: white; padding: 15px; box-shadow: 0 2px 5px rgba(0,0,0,0.1); border-radius: 8px; }
        .card img { width: 100%; border-radius: 8px; }
        .package .price { font-size: 22px; color: #0a6cff; font-weight: bold; }
        form { display: grid; gap: 10px; max-width: 400px; margin: auto; }
        form input, form textarea { padding: 10px; border: 1px solid #aaa; border-radius: 5px; }
        form button { background: #0a6cff; color: white; border: none; padding: 10px; cursor: pointer; }
    </style>
</head>
<body>

<header>
    <h1>SkyWay Travel Agency</h1>
    <nav>
        <a href="#home">Home</a>
        <a href="#destinations">Destinations</a>
        <a href="#packages">Packages</a>
        <a href="#contact">Contact</a>
    </nav>
</header>

<section id="home" class="hero">
    <h2>Your Journey Begins Here</h2>
    <p>Explore the world with amazing travel experiences.</p>
    <button onclick="showMessage()">Book Now</button>
</section>

<section id="destinations">
    <h2>Popular Destinations</h2>
    <div class="grid">
        <div class="card">
            <img src="https://images.unsplash.com/photo-1502602898657-3e91760cbb34" alt="Paris">
            <h3>Paris</h3>
            <p>The city of lights and romance.</p>
        </div>
        <div class="card">
            <img src="https://images.unsplash.com/photo-1491557345352-5929e343eb89" alt="New York">
            <h3>New York</h3>
            <p>The city that never sleeps.</p>
        </div>
        <div class="card">
            <img src="https://images.unsplash.com/photo-1505761671935-60b3a7427bad" alt="Tokyo">
            <h3>Tokyo</h3>
            <p>A blend of tradition and technology.</p>
        </div>
    </div>
</section>

<section id="packages">
    <h2>Travel Packages</h2>
    <div class="grid">
        <div class="package">
            <h3>Budget Trip</h3>
            <p>3 Days, 2 Nights</p>
            <p class="price">$299</p>
        </div>
        <div class="package">
            <h3>Standard Trip</h3>
            <p>5 Days, 4 Nights</p>
            <p class="price">$499</p>
        </div>
        <div class="package">
            <h3>Luxury Trip</h3>
            <p>7 Days, 6 Nights</p>
            <p class="price">$899</p>
        </div>
    </div>
</section>

<section id="contact">
    <h2>Contact Us</h2>
    <form id="contactForm">
        <input type="text" placeholder="Your Name" required>
        <input type="email" placeholder="Email" required>
        <textarea placeholder="Message" required></textarea>
        <button type="submit">Send</button>
    </form>
    <p id="response"></p>
</section>

<script>
    function showMessage() {
        alert("Thank you for choosing SkyWay Travel! Contact us to book your trip.");
    }

    document.getElementById("contactForm").addEventListener("submit", function(e) {
        e.preventDefault();
        document.getElementById("response").textContent = "Message sent! We will get back to you shortly.";
    });
</script>

</body>
</html>
```
