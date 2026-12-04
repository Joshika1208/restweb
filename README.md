# Ex.07 Restaurant Website
## Date: 01/12/2026
## Nama: JOSHIKA S
## Ref.no: 26006014

## AIM:
To develop a static Restaurant website to display the food items and services provided by them.

## DESIGN STEPS:

### Step 1:
Requirement collection.

### Step 2:
Creating the layout using HTML and CSS.

### Step 3:
Updating the sample content.

### Step 4:
Choose the appropriate style and color scheme.

### Step 5:
Validate the layout in various browsers.

### Step 6:
Validate the HTML code.

### Step 7:
Publish the website in the given URL.

## PROGRAM:
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Delicious Bites Restaurant</title>

    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: Arial, sans-serif;
            background: #fff8f0;
            color: #333;
        }

        header {
            background: #8b0000;
            color: white;
            text-align: center;
            padding: 30px;
        }

        header h1 {
            font-size: 38px;
        }

        nav {
            background: #333;
            padding: 15px;
            text-align: center;
        }

        nav a {
            color: white;
            text-decoration: none;
            margin: 15px;
            font-weight: bold;
        }

        nav a:hover {
            color: orange;
        }

        section {
            padding: 35px 20px;
            text-align: center;
        }

        h2 {
            color: #8b0000;
            margin-bottom: 20px;
        }

        .menu {
            display: flex;
            justify-content: center;
            flex-wrap: wrap;
            gap: 20px;
        }

        .card {
            background: white;
            width: 250px;
            padding: 20px;
            border-radius: 12px;
            box-shadow: 0 3px 10px #ccc;
        }

        .card img {
            width: 100%;
            height: 150px;
            object-fit: cover;
            border-radius: 10px;
        }

        .card h3 {
            margin: 12px;
        }

        .price {
            color: #8b0000;
            font-weight: bold;
        }

        footer {
            background: #333;
            color: white;
            text-align: center;
            padding: 20px;
        }

        @media(max-width: 600px) {
            nav a {
                display: inline-block;
                margin: 8px;
            }
        }
    </style>
</head>

<body>

<header>
    <h1>Delicious Bites</h1>
    <p>Fresh • Tasty • Hygienic</p>
</header>

<nav>
    <a href="#home">Home</a>
    <a href="#menu">Menu</a>
    <a href="#about">About</a>
    <a href="#contact">Contact</a>
</nav>

<section id="home">
    <h2>Welcome to Delicious Bites</h2>
    <p>Enjoy delicious food made with fresh ingredients!</p>
</section>

<section id="menu">
    <h2>Our Food Menu</h2>

    <div class="menu">

        <div class="card">
            <img src="https://images.unsplash.com/photo-1568901346375-23c9450c58cd?w=500" alt="Burger">
            <h3>Cheese Burger</h3>
            <p>Delicious cheese burger</p>
            <p class="price">₹150</p>
        </div>

        <div class="card">
            <img src="https://images.unsplash.com/photo-1513104890138-7c749659a591?w=500" alt="Pizza">
            <h3>Pizza</h3>
            <p>Fresh and cheesy pizza</p>
            <p class="price">₹250</p>
        </div>

        <div class="card">
            <img src="https://images.unsplash.com/photo-1555939594-58d7cb561ad1?w=500" alt="Grilled food">
            <h3>Grilled Chicken</h3>
            <p>Tasty grilled chicken</p>
            <p class="price">₹200</p>
        </div>

    </div>
</section>

<section id="about">
    <h2>About Us</h2>
    <p>Delicious Bites provides quality food and excellent
       service to our customers.</p>
</section>

<section id="contact">
    <h2>Contact Us</h2>
    <p>Address: Chennai, Tamil Nadu</p>
    <p>Phone: +91 9876543210</p>
    <p>Email: deliciousbites@gmail.com</p>
</section>

<footer>
    <p>© 2026 Delicious Bites Restaurant</p>
</footer>

</body>
</html>
```

## OUTPUT:
<img width="1920" height="1080" alt="Screenshot (49)" src="https://github.com/user-attachments/assets/fb831f57-8b56-49c0-9eaf-a451e6f1579b" />
<img width="1920" height="1080" alt="Screenshot (50)" src="https://github.com/user-attachments/assets/0b68f9d1-6103-49e2-8369-1a9ce8188a3d" />


## RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
