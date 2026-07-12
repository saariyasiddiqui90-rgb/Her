<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>I Have a Question... 👉👈</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            background: linear-gradient(135deg, #ffe5ec, #ffc2d1);
            overflow: hidden;
            padding: 20px;
        }

        .card {
            background: rgba(255, 255, 255, 0.9);
            padding: 40px;
            border-radius: 20px;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.1);
            text-align: center;
            max-width: 450px;
            width: 100%;
            transition: all 0.5s ease;
        }

        h1 {
            color: #ff4d6d;
            font-size: 2rem;
            margin-bottom: 20px;
        }

        p {
            color: #4a4a4a;
            font-size: 1.1rem;
            margin-bottom: 30px;
            line-height: 1.5;
        }

        .gif-container img {
            width: 150px;
            height: 150px;
            margin-bottom: 20px;
            border-radius: 10px;
        }

        .btn-container {
            display: flex;
            justify-content: center;
            gap: 20px;
            position: relative;
            min-height: 60px;
        }

        button {
            padding: 12px 35px;
            font-size: 1.1rem;
            font-weight: bold;
            border: none;
            border-radius: 50px;
            cursor: pointer;
            transition: transform 0.2s ease, background-color 0.2s ease;
        }

        #yes-btn {
            background-color: #ff4d6d;
            color: white;
            box-shadow: 0 5px 15px rgba(255, 77, 109, 0.4);
        }

        #yes-btn:hover {
            transform: scale(1.1);
            background-color: #ff758f;
        }

        #no-btn {
            background-color: #6c757d;
            color: white;
            position: absolute;
            left: calc(50% + 10px); /* Initial alignment next to Yes */
        }

        /* Hidden Class for Screen Transitions */
        .hidden {
            display: none !important;
        }

        /* Date Screen Styling */
        .input-group {
            margin-top: 20px;
            display: flex;
            flex-direction: column;
            gap: 15px;
        }

        input[type="text"] {
            padding: 12px 20px;
            border: 2px solid #ffc2d1;
            border-radius: 25px;
            font-size: 1rem;
            outline: none;
            text-align: center;
            transition: border-color 0.3s ease;
        }

        input[type="text"]:focus {
            border-color: #ff4d6d;
        }

        #submit-btn {
            background-color: #38b000;
            color: white;
            box-shadow: 0 5px 15px rgba(56, 176, 0, 0.4);
        }

        #submit-btn:hover {
            transform: scale(1.05);
            background-color: #007200;
        }
    </style>
</head>
<body>

    <!-- Screen 1: The Big Question -->
    <div id="question-card" class="card">
        <div class="gif-container">
            <!-- You can swap this placeholder image URL with any cute GIF you like -->
            <img src="https://media.giphy.com/media/v1.Y2lkPTc5MGI3NjExbWoxdnd5c3J5MzZ0M2t4cmN3MXJ2bW15d2d5c2J5d3J5MzZ0M2t4cmMmZXA9djFfZ2lmX3NlYXJjaCZjdD1n/c7sk1YIfJCUr6/giphy.gif" alt="Cute text animation">
        </div>
        <h1>Hey there! ✨</h1>
        <p>I really enjoy spending time with you, and I wanted to officially ask... Can I be your boyfriend? 😳</p>
        
        <div class="btn-container">
            <button id="yes-btn">Yes! ❤️</button>
            <button id="no-btn">No 💔</button>
        </div>
    </div>

    <!-- Screen 2: The Date Proposal -->
    <div id="date-card" class="card hidden">
        <div class="gif-container">
            <img src="https://media.giphy.com/media/v1.Y2lkPTc5MGI3NjExOHc3emN5cWtzcHl5d3RyeTN0M2t4cmN3MXJ2bW15d2d5c2J5d3J5MzZ0M2t4cmMmZXA9djFfZ2lmX3NlYXJjaCZjdD1n/lNyvkP6557XU48A31O/giphy.gif" alt="Happy dance">
        </div>
        <h1>Yay!! 🎉🥳</h1>
        <p>You just made my entire year! Since it's official, where would you like to go on our first formal date? 👇</p>
        
        <div class="input-group">
            <input type="text" id="date-location" placeholder="e.g., That cute coffee shop, sushi dinner, a walk in the park..." required>
            <button id="submit-btn">Let's Go! ✨</button>
        </div>
    </div>

    <script>
        const noBtn = document.getElementById('no-btn');
        const yesBtn = document.getElementById('yes-btn');
        const questionCard = document.getElementById('question-card');
        const dateCard = document.getElementById('date-card');
        const submitBtn = document.getElementById('submit-btn');
        const dateInput = document.getElementById('date-location');

        // Function to move the "No" button dynamically
        function moveNoButton() {
            // Switch button to absolute positioning relative to viewport once interacted with
            noBtn.style.position = 'fixed';
            
            // Calculate random positions within the screen boundaries safely
            const padding = 50;
            const randomX = Math.random() * (window.innerWidth - noBtn.offsetWidth - (padding * 2)) + padding;
            const randomY = Math.random() * (window.innerHeight - noBtn.offsetHeight - (padding * 2)) + padding;
            
            noBtn.style.left = `${randomX}px`;
            noBtn.style.top = `${randomY}px`;
        }

        // Event listeners for Desktop (mouseover) and Mobile (touchstart)
        noBtn.addEventListener('mouseover', moveNoButton);
        noBtn.addEventListener('touchstart', (e) => {
            e.preventDefault(); // Prevents accidental clicking on mobile
            moveNoButton();
        });

        // Event listener for the "Yes" button
        yesBtn.addEventListener('click', () => {
            questionCard.classList.add('hidden');
            dateCard.classList.remove('hidden');
        });

        // Action when she submits the date location
        submitBtn.addEventListener('click', () => {
            const location = dateInput.value.trim();
            if (location) {
                alert(`Perfect! ${location} sounds amazing. I'll lock it in! See you soon ❤️`);
                // Optional: You could redirect to a celebratory music video or page here
            } else {
                alert("Please type a place! I want to take you somewhere special! ✨");
            }
        });
    </script>
</body>
</html>
