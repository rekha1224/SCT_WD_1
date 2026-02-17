📌 Project Overview
This project is a Responsive Landing Page built using HTML, CSS, and JavaScript.
It demonstrates a fixed navigation bar that changes its style when the user scrolls the page.
The project was created as part of the SkillCraft Internship – Task 01.

🚀 Features


✅ Fixed navigation bar


✅ Navbar background changes on scroll


✅ Smooth hover effects on menu items


✅ Fully responsive design


✅ Mobile-friendly layout


✅ Clean and modern UI



🛠️ Technologies Used


HTML5 – Structure of the webpage


CSS3 – Styling and responsive design


JavaScript (Vanilla JS) – Scroll event handling



📂 Project Structure
Responsive-Landing-Page/
│
├── index.html   # Main HTML file (contains HTML, CSS & JS)
└── README.md    # Project documentation


🎯 How It Works


The navigation bar is fixed at the top using position: fixed.


A JavaScript scroll event listener detects when the page is scrolled.


When the scroll position is greater than 50px:


The scrolled class is added to the header.


The navbar background changes and a shadow appears.




window.addEventListener("scroll", function(){
 const navbar = document.getElementById("navbar");
 navbar.classList.toggle("scrolled", window.scrollY > 50);
});


📱 Responsive Design


Uses @media (max-width: 768px)


Navigation links stack vertically on smaller screens


Mobile-friendly layout



▶️ How to Run the Project


Download or clone the repository


Open the folder


Double-click on index.html


Open in any modern web browser


OR
git clone https://github.com/your-username/your-repo-name.git


📸 Preview
You can add a screenshot of your project here:
![Landing Page Screenshot](screenshot.png)


📧 Contact
For any queries:
Email: example@gmail.com

📄 License
This project is created for educational purposes as part of internship training.

If you want, I can also give you:


⭐ A more professional portfolio-style README


🎨 A stylish README with badges


📄 A short simple README (for quick submission)

