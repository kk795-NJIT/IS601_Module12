# Secure FastAPI Application with OAuth2 and Docker

This project demonstrates a secure FastAPI application with OAuth2 authentication, PostgreSQL database integration, and comprehensive Docker deployment setup.

## Features

- **OAuth2 Authentication**: Secure user authentication with JWT tokens
- **PostgreSQL Database**: Robust data persistence
- **Docker Integration**: Containerized deployment with Docker Compose
- **Automated Testing**: Comprehensive test suite with pytest
- **CI/CD Pipeline**: GitHub Actions for automated testing and deployment
- **Production Ready**: Nginx reverse proxy and production configurations

## Project Structure

```
.
├── .github/
│   └── workflows/
│       └── production.yml
├── alembic/
│   └── versions/
├── app/
│   ├── dependencies.py
│   ├── main.py
│   ├── models.py
│   ├── routers/
│   ├── schemas.py
│   └── utils/
├── tests/
├── docker-compose.yml
├── Dockerfile
├── requirements.txt
└── README.md
```

## Getting Started

### Prerequisites

- Docker and Docker Compose
- Python 3.11+
- PostgreSQL (for local development)

### Docker Hub Repository

The Docker image for this project is available at:
https://hub.docker.com/repository/docker/kk795/secure-fastapi-app/general

### Installation

1. Clone the repository:
```bash
git clone https://github.com/kk795-NJIT/IS601_Module12.git
cd IS601_Module12
```

2. Create a `.env` file in the root directory:
```env
DATABASE_URL=postgresql://user:password@db:5432/myappdb
SECRET_KEY=your-secret-key-here
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=30
```

3. Build and run with Docker Compose:
```bash
docker-compose up --build
```

The application will be available at `http://localhost:8000`

## Docker Deployment

### Building the Docker Image

```bash
docker build -t kk795/secure-fastapi-app:latest .
```

### Running with Docker Compose

```bash
docker-compose up -d
```

This will start:
- FastAPI application on port 8000
- PostgreSQL database on port 5432
- Nginx reverse proxy on port 80

### Pushing to Docker Hub

```bash
docker tag kk795/secure-fastapi-app:latest kk795/secure-fastapi-app:v1.0
docker push kk795/secure-fastapi-app:latest
docker push kk795/secure-fastapi-app:v1.0
```

## API Documentation

Once the application is running, you can access:

- **Swagger UI**: http://localhost:8000/docs
- **ReDoc**: http://localhost:8000/redoc

## Authentication

### Register a New User

```bash
curl -X POST "http://localhost:8000/register" \
  -H "Content-Type: application/json" \
  -d '{
    "username": "testuser",
    "email": "test@example.com",
    "password": "securepassword123"
  }'
```

### Login

```bash
curl -X POST "http://localhost:8000/token" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "username=testuser&password=securepassword123"
```

### Access Protected Endpoints

```bash
curl -X GET "http://localhost:8000/users/me" \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN"
```

## Testing

### Running Tests Locally

```bash
# Install dependencies
pip install -r requirements.txt

# Run tests
pytest tests/ -v

# Run with coverage
pytest tests/ --cov=app --cov-report=html
```

### Running Tests in Docker

```bash
docker-compose run web pytest tests/ -v
```

## CI/CD Pipeline

The project uses GitHub Actions for continuous integration and deployment:

1. **On Push to Main**:
   - Runs all tests
   - Builds Docker image
   - Pushes to Docker Hub
   - Deploys to production

2. **On Pull Request**:
   - Runs all tests
   - Reports coverage

## Database Migrations

Using Alembic for database migrations:

```bash
# Create a new migration
alembic revision --autogenerate -m "Description of changes"

# Apply migrations
alembic upgrade head

# Rollback
alembic downgrade -1
```

## Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `DATABASE_URL` | PostgreSQL connection string | Required |
| `SECRET_KEY` | JWT secret key | Required |
| `ALGORITHM` | JWT algorithm | HS256 |
| `ACCESS_TOKEN_EXPIRE_MINUTES` | Token expiration time | 30 |

## Security Features

- **Password Hashing**: bcrypt for secure password storage
- **JWT Tokens**: Secure authentication tokens
- **CORS Configuration**: Configurable CORS settings
- **SQL Injection Prevention**: SQLAlchemy ORM
- **Environment Variables**: Sensitive data in .env files

## Production Deployment

### Using Docker Compose

```bash
# Build and start services
docker-compose -f docker-compose.yml up -d

# View logs
docker-compose logs -f

# Stop services
docker-compose down
```

### Using Kubernetes

```bash
# Apply configurations
kubectl apply -f k8s/

# Check status
kubectl get pods
kubectl get services
```

## Monitoring and Logging

- Application logs are available via Docker logs
- Database logs in PostgreSQL container
- Nginx access and error logs

```bash
# View application logs
docker-compose logs -f web

# View database logs
docker-compose logs -f db

# View nginx logs
docker-compose logs -f nginx
```

## Troubleshooting

### Database Connection Issues

```bash
# Check database container
docker-compose ps db

# Access database shell
docker-compose exec db psql -U user -d myappdb
```

### Application Not Starting

```bash
# Check logs
docker-compose logs web

# Rebuild containers
docker-compose down
docker-compose up --build
```

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## Development Workflow

### Setting Up Development Environment

```bash
# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Install development dependencies
pip install -r requirements-dev.txt
```

### Running Locally

```bash
# Start the application
uvicorn app.main:app --reload

# Run tests
pytest tests/

# Format code
black app/ tests/

# Lint code
flake8 app/ tests/
```

## API Endpoints

### Authentication
- `POST /register` - Register a new user
- `POST /token` - Login and get access token
- `POST /refresh` - Refresh access token

### Users
- `GET /users/me` - Get current user profile
- `PUT /users/me` - Update current user profile
- `DELETE /users/me` - Delete current user account

### Admin
- `GET /admin/users` - List all users (admin only)
- `DELETE /admin/users/{user_id}` - Delete user (admin only)

## Performance Optimization

- **Connection Pooling**: Database connection pooling with SQLAlchemy
- **Caching**: Redis integration for session management
- **Async Operations**: Async/await for non-blocking operations
- **Load Balancing**: Nginx for load balancing multiple instances

## Backup and Recovery

### Database Backup

```bash
# Backup database
docker-compose exec db pg_dump -U user myappdb > backup.sql

# Restore database
docker-compose exec -T db psql -U user myappdb < backup.sql
```

### Application Data Backup

```bash
# Backup volumes
docker run --rm --volumes-from secure-fastapi-app_db_1 \
  -v $(pwd):/backup ubuntu tar cvf /backup/backup.tar /var/lib/postgresql/data
```

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Acknowledgments

- FastAPI documentation and community
- Docker and Docker Compose teams
- PostgreSQL community
- OAuth2 and JWT standards

## Support

For issues and questions:
- Create an issue on GitHub
- Contact: kk795@njit.edu

## Changelog

### Version 1.0.0 (2024-12-08)
- Initial release
- OAuth2 authentication
- PostgreSQL integration
- Docker deployment
- CI/CD pipeline

## Roadmap

- [ ] Add Redis caching
- [ ] Implement rate limiting
- [ ] Add email verification
- [ ] Implement password reset
- [ ] Add two-factor authentication
- [ ] Create admin dashboard
- [ ] Add API documentation
- [ ] Implement file upload functionality

## Related Projects

- [FastAPI](https://fastapi.tiangolo.com/)
- [SQLAlchemy](https://www.sqlalchemy.org/)
- [Alembic](https://alembic.sqlalchemy.org/)
- [Docker](https://www.docker.com/)

## Resources

### Documentation
- [FastAPI Documentation](https://fastapi.tiangolo.com/)
- [Docker Documentation](https://docs.docker.com/)
- [PostgreSQL Documentation](https://www.postgresql.org/docs/)

### Tutorials
- [FastAPI Tutorial](https://fastapi.tiangolo.com/tutorial/)
- [Docker Tutorial](https://docs.docker.com/get-started/)
- [OAuth2 with FastAPI](https://fastapi.tiangolo.com/tutorial/security/oauth2-jwt/)

### Additional Resources
- [Python Best Practices](https://docs.python-guide.org/)
- [REST API Design](https://restfulapi.net/)
- [Docker Best Practices](https://docs.docker.com/develop/dev-best-practices/)

## Docker Hub

The official Docker image for this project is hosted on Docker Hub:
https://hub.docker.com/repository/docker/kk795/secure-fastapi-app/general

### Pulling the Image

```bash
docker pull kk795/secure-fastapi-app:latest
```

### Running the Image

```bash
docker run -d \
  -p 8000:8000 \
  -e DATABASE_URL=postgresql://user:password@db:5432/myappdb \
  -e SECRET_KEY=your-secret-key \
  kk795/secure-fastapi-app:latest
```

## Contact

- **Author**: kk795
- **Email**: kk795@njit.edu
- **GitHub**: https://github.com/kk795-NJIT
- **Docker Hub**: https://hub.docker.com/u/kk795

---

**Note**: This is a demonstration project for educational purposes. Please ensure to implement additional security measures for production use.