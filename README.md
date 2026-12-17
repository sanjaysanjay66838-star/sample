
<!DOCTYPE html>
<html>
<head>
    <title>My First Websitess</title>

    <style>
        body {
            font-family: Arial, sans-serif;
            background: #f0f4ff;
            margin: 0;
            text-align: center;
        }

        header {
            background: #2563eb;
            color: white;
            padding: 25px;
        }

        nav {
            background: #1e293b;
            padding: 15px;
        }

        nav a {
            color: white;
            text-decoration: none;
            margin: 15px;
        }

        .content {
            padding: 50px 20px;
        }

        button {
            background: #2563eb;
            color: white;
            padding: 12px 25px;
            border: none;
            border-radius: 8px;
            cursor: pointer;
        }

        footer {
            background: #1e293b;
            color: white;
            padding: 15px;
            margin-top: 50px;
        }
    </style>
</head>

<body>

    <header>
        <h1>Welcome to My Website</h1>
        <p>My First HTML Project</p>
    </header>

    <nav>
        <a href="#home">Home</a>
        <a href="#about">About</a>
        <a href="#contact">Contact</a>
    </nav>

    <div class="content" id="home">
        <h2>Home Page</h2>
        <p>This is my first website using HTML and CSS.</p>

        <button onclick="showMessage()">
            Click Me
        </button>

        <h3 id="message"></h3>
    </div>

    <div class="content" id="about">
        <h2>About Us</h2>
        <p>We are learning website development.</p>
    </div>

    <div class="content" id="contact">
        <h2>Contact Us</h2>
        <p>Email: example@gmail.com</p>
    </div>

    <footer>
        <p>Copyright © 2026 My Website</p>
    </footer>

    <script>
        function showMessage() {
            document.getElementById("message").innerHTML =
            "Hello! Welcome to my website!";
        }
    </script>

</body>
</html>
