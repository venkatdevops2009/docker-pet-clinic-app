# Pet Clinic Management System

A comprehensive Spring Boot web application for managing pet clinic operations, including owner profiles, pet health records, veterinarian management, and appointment scheduling. **Now containerized with Docker for easy deployment!**

## Features

✅ **Owner Management** - Register, edit, and manage pet owners  
✅ **Pet Registry** - Track pets with breed, type, and health history  
✅ **Health Records** - Comprehensive health tracking with vaccinations, treatments, and medications  
✅ **Veterinarian Profiles** - Manage vet profiles with specialties and experience  
✅ **Appointment Scheduling** - Book and track pet appointments  
✅ **Responsive UI** - Beautiful Bootstrap 5 interface with mobile support  
✅ **Data Validation** - Input validation and error handling  
✅ **Database Persistence** - MySQL backend with JPA/Hibernate  
✅ **Docker Support** - Containerized application and database for seamless deployment  

## Tech Stack

- **Backend**: Spring Boot 3.1.5
- **Frontend**: Thymeleaf Templates + Bootstrap 5
- **Database**: MySQL 8.0+
- **ORM**: Spring Data JPA + Hibernate
- **Build**: Maven 3.8+
- **Java**: JDK 17+
- **Containerization**: Docker & Docker Compose

## Quick Start with Docker

### Prerequisites

- **Docker**: Download from [docker.com](https://www.docker.com)
- **Docker Compose**: Included with Docker Desktop

### Verify Installation

```bash
docker --version
docker-compose --version
```

### Run Application with Docker Compose

```bash
# Clone and navigate to the repository
git clone https://github.com/venkatdevops2009/docker-pet-clinic-app.git
cd docker-pet-clinic-app

# Start services
docker-compose up -d

# View logs
docker-compose logs -f

# Stop services
docker-compose down
```

The application will be available at: **http://localhost**

**Database**: MySQL accessible on `localhost:3306`
- Username: `petclinic`
- Password: `petclinic`
- Database: `petclinic`

## Local Development Setup

### Prerequisites

- **Java 17+**: Download from [java.com](https://www.java.com)
- **Maven 3.8+**: Download from [maven.apache.org](https://maven.apache.org)
- **MySQL 8.0+**: Download from [mysql.com](https://www.mysql.com)
- **IDE**: IntelliJ IDEA, Eclipse, or VS Code with Java extensions

### Verify Installation

```bash
java -version
mvn --version
mysql --version
```

## Local Installation & Setup

### Step 1: Create Project Structure

```bash
# Navigate to your projects directory
cd d:\terraform practise

# Create Maven project
mvn archetype:generate ^
  -DgroupId=com.petclinic ^
  -DartifactId=petclinc-app ^
  -DarchetypeArtifactId=maven-archetype-quickstart ^
  -DinteractiveMode=false

cd petclinc-app

# Create directory structure
mkdir -p src\main\java\com\petclinic\{model,repository,service,controller}
mkdir -p src\main\resources\{templates,static\css}
mkdir -p src\test\java\com\petclinic
```

### Step 2: Copy Project Files

Copy the following files to their respective locations:

**pom.xml** → `petclinc-app/`

**Java Files** → `src/main/java/com/petclinic/`:
- Model Classes (entities) → `model/`
  - Owner.java, Pet.java, HealthRecord.java
  - Veterinarian.java, Appointment.java
  - PetType.java, Specialty.java
- Repository Classes → `repository/`
  - OwnerRepository.java, PetRepository.java, etc.
- Service Classes → `service/`
  - OwnerService.java, PetService.java, etc.
- Controller Classes → `controller/`
  - HomeController.java, OwnerController.java, etc.
- Application Class → `PetClinicApplication.java`

**Configuration** → `src/main/resources/`:
```
application.yml
```

**HTML Templates** → `src/main/resources/templates/`:
```
index.html
owners/
  - list.html
  - form.html
  - detail.html
pets/
  - list.html
  - form.html
  - detail.html
health-records/
  - list.html
  - form.html
vets/
  - list.html
  - detail.html
  - form.html
appointments/
  - list.html
  - form.html
```

### Step 3: Configure MySQL

**Create Database:**
```sql
CREATE DATABASE IF NOT EXISTS petclinic;
USE petclinic;
```

**Update application.yml** (in `src/main/resources/`):
```yaml
spring:
  datasource:
    url: jdbc:mysql://localhost:3306/petclinic?createDatabaseIfNotExist=true&useSSL=false&serverTimezone=UTC
    username: root
    password: YOUR_MYSQL_PASSWORD
    driver-class-name: com.mysql.cj.jdbc.Driver
  
  jpa:
    hibernate:
      ddl-auto: update
    properties:
      hibernate:
        dialect: org.hibernate.dialect.MySQL8Dialect
        format_sql: true

server:
  port: 8080
```

### Step 4: Build & Run

**Install Dependencies:**
```bash
mvn clean install
```

**Run Application:**
```bash
mvn spring-boot:run
```

**Or using Java:**
```bash
mvn clean package
java -jar target/petclinc-app-1.0.0.jar
```

The application will start at: **http://localhost:8080**

## Docker Architecture

### Services

The Docker Compose configuration defines two main services:

#### 1. MySQL Service (`petclinic-mysql`)
- **Image**: Custom built from `./mysql/Dockerfile`
- **Image Tag**: `piridi/petclinc-mysql:v1`
- **Port**: `3306:3306`
- **Environment Variables**:
  - `MYSQL_ROOT_PASSWORD`: root
  - `MYSQL_DATABASE`: petclinic
  - `MYSQL_USER`: petclinic
  - `MYSQL_PASSWORD`: petclinic
- **Volumes**: `mysql-data:/var/lib/mysql` (persistent data)
- **Health Check**: MySQL admin ping with 10s interval, 10 retries

#### 2. Pet Clinic App Service (`petclinic-app`)
- **Image**: Custom built from `./petclinc/Dockerfile`
- **Image Tag**: `piridi/petclinc:v1`
- **Port**: `80:8080` (HTTP)
- **Depends On**: MySQL (waits for service_healthy status)
- **Restart Policy**: Always

### Named Volumes

- `mysql-data`: Persists MySQL data across container restarts

## Usage Guide

### Dashboard
- View system statistics (total owners, pets, vets, appointments)
- Quick access to add new records

### Owners
- **Add Owner**: Click "Add Owner" button
- **View Owner**: Click "View" to see owner details and pets
- **Edit Owner**: Click "Edit" to modify information
- **Delete Owner**: Click "Delete" (deletes owner and associated pets)

### Pets
- **Add Pet**: Click "Add Pet" → select pet type and owner
- **View Pet Details**: See owner info, health records, and appointments
- **Update Pet**: Edit name, breed, color, DOB
- **Access Health Records**: Click "View All Records" from pet detail page

### Health Records (Core Feature)
- **Add Record**: Click "Add Record" or use pet detail page
- **Fill Details**:
  - Pet Selection
  - Record Type (Vaccination, Treatment, Checkup, etc.)
  - Record Date
  - Veterinarian
  - Description, Diagnosis, Treatment
  - Medication & Dosage
  - Additional Notes
- **View History**: See all records for a pet sorted by date
- **Edit/Delete**: Modify existing records

### Veterinarians
- **View Vets**: See all veterinarians with specialties
- **Add Vet**: Register new veterinarian
- **Add Specialties**: Link specialties to veterinarians

### Appointments
- **Book Appointment**: Select pet, vet, date/time, reason
- **View Upcoming**: See upcoming appointments
- **Update Status**: Mark as scheduled, completed, or cancelled
- **Manage Appointments**: Edit or cancel bookings

## API Endpoints

### Owners
- `GET /owners` - List all owners
- `GET /owners/{id}` - Get owner details
- `POST /owners` - Create new owner
- `POST /owners/{id}` - Update owner
- `POST /owners/{id}/delete` - Delete owner

### Pets
- `GET /pets` - List all pets
- `GET /pets/{id}` - Get pet details
- `GET /pets/owner/{ownerId}` - Pets of specific owner
- `POST /pets` - Create new pet
- `POST /pets/{id}` - Update pet
- `POST /pets/{id}/delete` - Delete pet

### Health Records
- `GET /health-records` - List all records
- `GET /health-records/pet/{petId}` - Records for specific pet
- `POST /health-records` - Add health record
- `POST /health-records/{id}` - Update record
- `POST /health-records/{id}/delete` - Delete record

### Veterinarians
- `GET /vets` - List all vets
- `GET /vets/{id}` - Get vet details
- `POST /vets` - Register new vet
- `POST /vets/{id}` - Update vet
- `POST /vets/{id}/delete` - Delete vet

### Appointments
- `GET /appointments` - List all appointments
- `GET /appointments/upcoming` - Upcoming appointments
- `POST /appointments` - Book appointment
- `POST /appointments/{id}` - Update appointment
- `POST /appointments/{id}/delete` - Cancel appointment
- `POST /appointments/{id}/status` - Update appointment status

## Database Schema

### Tables
- `owners` - Pet owner information
- `pet_types` - Types of pets (Dog, Cat, etc.)
- `pets` - Pet records with owner references
- `veterinarians` - Vet profiles and credentials
- `specialties` - Veterinary specialties
- `vet_specialties` - Join table for vet specialties
- `health_records` - Complete health history per pet
- `appointments` - Scheduled appointments

## Repository Structure

```
docker-pet-clinic-app/
├── README.md
├── docker-compose.yml          # Docker Compose configuration
├── mysql/                       # MySQL Docker configuration
│   └── Dockerfile             # MySQL container build
├── petclinc/                    # Spring Boot application
│   ├── Dockerfile             # Application container build
│   ├── pom.xml                # Maven configuration
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/com/petclinic/
│   │   │   │   ├── PetClinicApplication.java
│   │   │   │   ├── model/        # Entity classes
│   │   │   │   ├── repository/   # Data access layer
│   │   │   │   ├── service/      # Business logic layer
│   │   │   │   └── controller/   # Controller layer
│   │   │   └── resources/
│   │   │       ├── application.yml
│   │   │       ├── templates/    # Thymeleaf templates
│   │   │       │   ├── index.html
│   │   │       │   ├── owners/
│   │   │       │   ├── pets/
│   │   │       │   ├── health-records/
│   │   │       │   ├── vets/
│   │   │       │   └── appointments/
│   │   │       └── static/
│   │   │           └── css/      # Bootstrap & custom CSS
│   │   └── test/
│   │       └── java/com/petclinic/
│   └── target/
└── volumes/
    └── mysql-data/              # Persistent MySQL data
```

## Docker Management Commands

### Build Images

```bash
# Build all services
docker-compose build

# Build specific service
docker-compose build mysql
docker-compose build petclinic

# Rebuild without cache
docker-compose build --no-cache
```

### Container Management

```bash
# Start services in background
docker-compose up -d

# Start with logs
docker-compose up

# Stop services
docker-compose stop

# Stop and remove containers
docker-compose down

# Remove all volumes
docker-compose down -v

# View running containers
docker-compose ps

# View logs
docker-compose logs -f

# View specific service logs
docker-compose logs -f petclinic
docker-compose logs -f mysql
```

### Troubleshooting Docker

```bash
# Check service status
docker-compose ps

# View detailed logs
docker-compose logs mysql
docker-compose logs petclinic

# Inspect MySQL container
docker exec -it petclinic-mysql mysql -u petclinic -p petclinic

# Execute command in running container
docker exec -it petclinic-app bash
```

## Troubleshooting

### MySQL Connection Error (Docker)
```
Solution: Ensure MySQL service is healthy
docker-compose ps          # Check status
docker-compose logs mysql  # View MySQL logs
```

### Port 80 Already in Use (Docker)
```
Solution: Change port mapping in docker-compose.yml:
ports:
  - "8080:8080"  # Change external port to 8080
```

### Port 3306 Already in Use (Docker)
```
Solution: Change port mapping in docker-compose.yml:
ports:
  - "3307:3306"  # Change external port to 3307
```

### Container Won't Start
```
Solution: Check logs
docker-compose logs petclinic
docker-compose logs mysql

# Rebuild and restart
docker-compose down
docker-compose build --no-cache
docker-compose up -d
```

### MySQL Connection Error (Local Development)
```
Solution: Verify MySQL is running and credentials in application.yml are correct
Windows: services.msc → MySQL8.0 → check if Running
```

### Port 8080 Already in Use (Local)
```
Solution: Change port in application.yml:
server:
  port: 8081
```

### Validation Errors
```
Solution: All required fields are marked with *. Ensure they are filled.
```

### Database Not Found
```
Solution: Ensure createDatabaseIfNotExist=true in JDBC URL (already set)
```

## Development Tips

### Hot Reload (Development)
```bash
mvn spring-boot:run -Dspring-boot.run.arguments='--spring.devtools.restart.enabled=true'
```

### View Generated SQL
Enable in application.yml:
```yaml
spring:
  jpa:
    show-sql: true
```

### Database Migration
Tables are auto-created with `ddl-auto: update` - Hibernate generates schema from entities.

## Performance Optimization

- ✅ Entity relationships configured with lazy loading
- ✅ Indexed primary and foreign keys
- ✅ Service layer handles business logic
- ✅ Thymeleaf template caching enabled (production)
- ✅ Docker containerization enables horizontal scaling

## Security Considerations

For production deployment:
1. Use environment variables for database credentials (change defaults in docker-compose.yml)
2. Implement Spring Security for authentication
3. Add HTTPS/SSL configuration
4. Implement input sanitization
5. Add CSRF protection
6. Use password encryption for user accounts
7. Use private Docker registries for images
8. Implement network policies between containers

## Contributing

Guidelines for extending the application:
1. Follow existing code structure
2. Use dependency injection
3. Add validation annotations for user input
4. Update both entity and template for new features
5. Test CRUD operations thoroughly
6. Update Docker configuration if needed

## License

This project is provided as-is for educational and commercial use.

## Support

For issues or questions:

### Docker Deployment
1. Check Docker logs: `docker-compose logs`
2. Verify services: `docker-compose ps`
3. Ensure ports are available
4. Check Docker daemon is running

### Local Development
1. Check Troubleshooting section
2. Verify all prerequisites are installed
3. Ensure MySQL is running and accessible
4. Review application logs in console

### General Support
1. Check Troubleshooting section
2. Verify all prerequisites are installed
3. Review application logs
4. Check database connectivity

---

**Happy Pet Clinic Management! 🐾**

Built with ❤️ for pet lovers worldwide.
Docker containerization by: venkatdevops2009
