Django Social Bookmarks

A social image-bookmarking web application built with Django and Redis. Users can create accounts or sign in with Google OAuth2, bookmark images from any external website using a custom JavaScript bookmarklet, follow other users, view a real-time activity feed, and explore top-ranked images powered by Redis.

💡 What This Project Demonstrates (For Recruiters)

While following the core architecture of Django 4 by Example, this repository highlights practical backend engineering skills beyond basic CRUD apps:
• In-Memory Caching & Rankings (Redis): Offloaded real-time view counters (INCR) and popularity leaderboards (ZINCRBY / ZRANGE) from SQLite to Redis to prevent database bottlenecks on high-frequency updates.
• Decoupled Activity Stream (Signals & ContentTypes): Used Django's GenericForeignKey and m2m_changed signals to record user actions (likes, follows, new bookmarks) cleanly across separate apps.
• Query Optimization: Prevented N+1 query issues on feeds and user lists using select_related() and prefetch_related().
• AJAX / Fetch API Interactions: Built smooth, no-reload user interactions for liking images, following users, and infinite-scroll pagination.
• External Bookmarklet & OAuth2: Integrated a cross-origin JavaScript bookmarklet to scrape external images and social-auth-app-django for Google OAuth2 authentication.
• Security Best Practices: Isolated API keys and secret credentials using environment variables (.env) and proper .gitignore rules.

🚀 Key Features

• User Accounts & Google Login: Registration, login/logout, password reset, profile editing, and Google OAuth2 authentication.
• JavaScript Bookmarklet: Drag-and-drop browser tool that extracts images from external websites, generates thumbnails (easy-thumbnails), and saves them to the platform.
• Follow System & Activity Feed: Follow/unfollow creators and track recent actions from followed users in a live timeline.
• Likes & Redis Image Ranking: Instant AJAX likes and a dynamic "Most Viewed Images" leaderboard powered by Redis sorted sets.

🛠️ Tech Stack

• Backend: Python 3, Django 4
• Database & In-Memory Store: SQLite, Redis (redis-py)
• Authentication & Media: social-auth-app-django (Google OAuth2), Pillow, easy-thumbnails
• Frontend: HTML5, CSS3, Vanilla JavaScript (Fetch API)

⚙️ How to Run Locally

1. Clone the repositorybash
git clone https://github.com/davlatbekm/django-social-bookmarks.git
cd django-social-bookmarks
Use code with caution.
2. Create and activate a virtual environmentbash
python -m venv venv
# Windows
venv\Scripts\activate
# macOS / Linux
source venv/bin/activate
Use code with caution.
3. Install dependenciesbash
pip install -r requirements.txt
Use code with caution.
4. Start Redis
Make sure Redis is running locally on port 6379 (via local installation, WSL, or Docker):bash
docker run -it --rm --name redis -p 6379:6379 redis
Use code with caution.
5. Set up environment variables
Create a .env file in the root directory and add your keys:env
SOCIAL_AUTH_GOOGLE_OAUTH2_KEY=your-google-client-id
SOCIAL_AUTH_GOOGLE_OAUTH2_SECRET=your-google-client-secret
Use code with caution.
6. Apply migrations and run the serverbash
python manage.py migrate
python manage.py runserver
Use code with caution.
Open http://127.0.0.1:8000/ in your browser.

📚 Credits & Source

The core application code and architecture are based on Chapters 4–7 of Django 4 by Example by Antonio Melé, customized with environment-based secret management for secure GitHub version control.
