# AI Receptionist System

An intelligent, AI-powered receptionist system that transforms business websites into interactive chatbots capable of handling customer inquiries and managing appointments autonomously.

## 🚀 Features

- **Intelligent Business Onboarding**: Register businesses and automatically scrape their websites to build comprehensive knowledge bases
- **Advanced RAG System**: Uses LangChain and OpenAI embeddings with ChromaDB for context-aware responses
- **Multi-Tool AI Agent**: Equipped with tools for document search, real-time website queries, calendar management, and appointment booking
- **Modern Web Interface**: Sleek, responsive UI with glassmorphism design for receptionist, chatbot, and AI call experiences
- **RESTful API**: Complete Django REST Framework API for seamless integration
- **Appointment Management**: Full CRUD operations for scheduling and managing customer appointments
- **Real-time Calendar Integration**: Check availability and book slots dynamically
- **Multi-Domain Support**: Optimized for Health & Wellness, Personal Care, Professional Services, Hospitality, Education, and more

## 🛠️ Tech Stack

### Backend
- **Django 6.0.2** - High-level Python web framework
- **Django REST Framework** - Powerful API toolkit
- **PostgreSQL** - Robust relational database
- **LangChain** - Framework for developing LLM applications
- **OpenAI GPT-4o-mini** - Advanced language model for conversational AI
- **ChromaDB** - Vector database for embeddings
- **BeautifulSoup** - Web scraping capabilities

### Frontend
- **HTML5/CSS3** - Modern web standards with custom glassmorphism design
- **JavaScript** - Interactive client-side functionality
- **Google Fonts (Outfit)** - Clean, professional typography

### Deployment & DevOps
- **Gunicorn** - Python WSGI HTTP Server
- **WhiteNoise** - Static file serving for Django
- **Render/Heroku** - Cloud deployment platforms
- **Docker-ready** - Containerized deployment support

## 📋 Prerequisites

- Python 3.8+
- PostgreSQL database
- OpenAI API key
- Node.js (for frontend assets, if applicable)

## 🔧 Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/ai-receptionist-system.git
   cd ai-receptionist-system
   ```

2. **Create virtual environment**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Environment setup**
   ```bash
   cp .env.example .env
   ```
   
   Configure your `.env` file with:
   ```
   DEBUG=True
   SECRET_KEY=your-secret-key
   OPENAI_API_KEY=your-openai-api-key
   DATABASE_URL=postgresql://user:password@localhost:5432/ai_reservation
   ALLOWED_HOSTS=localhost,127.0.0.1
   ```

5. **Database migration**
   ```bash
   python manage.py migrate
   ```

6. **Create superuser (optional)**
   ```bash
   python manage.py createsuperuser
   ```

## 🚀 Usage

### Development Server
```bash
python manage.py runserver
```

Access the application at `http://localhost:8000`

### API Endpoints

#### Business Management
- `GET/POST /api/businesses/` - List/Create businesses
- `GET/PUT/DELETE /api/businesses/{id}/` - Retrieve/Update/Delete business

#### Appointments
- `GET/POST /api/appointments/` - List/Create appointments
- `GET/PUT/DELETE /api/appointments/{id}/` - Manage specific appointments

#### Embeddings
- `GET/POST /api/embeddings/` - Vector data management

### Web Interface Pages
- `/business/{name}/chatbot/` - AI Chatbot interface
- `/business/{name}/receptionist/` - Full receptionist experience
- `/business/{name}/ai-call/` - AI phone call simulation
- `/global-chat/` - Global chat interface

## 🧪 Testing

Run the test suite:
```bash
python manage.py test
```

### Sample Test Commands
```bash
# Test booking functionality
python tmp/test_booking.py

# Test RAG system
python tmp/test_rag.py

# Test API endpoints
python tmp/test_api_product.py
```

## 🚢 Deployment

### Heroku/Render Deployment
1. Set environment variables in your deployment platform
2. The `build.sh` script handles dependency installation and static file collection
3. Procfile configures the Gunicorn server

### Environment Variables
```
DEBUG=False
SECRET_KEY=your-production-secret
OPENAI_API_KEY=your-openai-key
DATABASE_URL=your-database-url
ALLOWED_HOSTS=yourdomain.com
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 📞 Support

For support and questions, please open an issue on GitHub or contact the development team.

---

## Developer

**MD. ABDUL HAMIM LEON**  
Flutter Developer | AI | Automation | Django Engineering  
Smart mobile applications powered by AI & scalable backend systems

**Follow me also:**  

Personal portfolio: https://hamim-info.vercel.app/  
For business inquiry: https://devengine-three.vercel.app/