<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Contact | GreenThumb</title>
  <link rel="stylesheet" href="style.css" />
</head>
<body>
  <div class="container">
    <h1>🌱 Contact GreenThumb</h1>
    <p>Have a question, idea, or just want to say hi? Drop us a message below!</p>

    <form action="mailto:your.email@example.com" method="POST" enctype="text/plain" class="contact-form">
      <label for="name">Name</label>
      <input type="text" id="name" name="name" placeholder="Your name" required />

      <label for="email">Email</label>
      <input type="email" id="email" name="email" placeholder="you@example.com" required />

      <label for="message">Message</label>
      <textarea id="message" name="message" rows="5" placeholder="Write your message..." required></textarea>

      <button type="submit">Send 🌼</button>
    </form>

    <p class="back-link">
      <a href="index.html">← Back to Home</a>
    </p>
  </div>
</body>
</html>
🎨 (Optional) style.css Add-on for Contact Form
If you already have a style.css, just add this to it:

css
Copy
Edit
.contact-form {
  display: flex;
  flex-direction: column;
  gap: 1rem;
  max-width: 500px;
  margin-top: 2rem;
}

.contact-form input,
.contact-form textarea {
  padding: 0.75rem;
  border: 1px solid #ccc;
  border-radius: 8px;
  font-size: 1rem;
}

.contact-form button {
  background-color: #38a169;
  color: white;
  border: none;
  padding: 0.75rem;
  font-size: 1rem;
  border-radius: 8px;
  cursor: pointer;
}

.contact-form button:hover {
  background-color: #2f855a;
}

.back-link {
  margin-top: 2rem;
}
