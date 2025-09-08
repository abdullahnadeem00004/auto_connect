# Auto Connect - Car Trading Platform

A comprehensive web-based car trading platform built with PHP and MySQL. Auto Connect allows users to buy and sell cars through an intuitive web interface.

## Features

### For Buyers

- Browse available cars with detailed listings
- Search and filter cars by various criteria
- View car details including images and specifications
- User registration and authentication

### For Sellers

- List cars for sale with images and descriptions
- Manage car listings through admin panel
- Upload multiple car images
- Edit and delete car listings

### General Features

- Responsive web design
- Image upload and management
- User authentication system
- Admin panel for car management
- Search functionality
- Contact information and about pages

## Technology Stack

- **Frontend**: HTML5, CSS3, JavaScript
- **Backend**: PHP
- **Database**: MySQL
- **File Upload**: PHP file handling for car images

## Project Structure

```
├── index.php           # Homepage
├── about.html         # About page
├── contact.html       # Contact information
├── register.html      # User registration form
├── register.php       # Registration processing
├── sell.html          # Car selling form
├── sell.php           # Car submission processing
├── list.php           # Display all cars
├── search.php         # Search functionality
├── buyer.php          # Buyer interface
├── admin.php          # Admin panel
├── delete_car.php     # Car deletion functionality
├── style.css          # Main stylesheet
├── footer.html        # Footer component
├── uploads/           # Car images directory
└── Database for Import/
    └── project_phase1.sql  # Database schema
```

## Installation

1. Clone the repository
2. Import the database schema from `Database for Import/project_phase1.sql`
3. Configure your database connection in the PHP files
4. Set up a web server (Apache/Nginx) with PHP support
5. Place the project files in your web server's document root
6. Ensure the `uploads/` directory has write permissions

## Usage

1. Access the homepage at your web server URL
2. Register as a new user or browse existing listings
3. Use the search functionality to find specific cars
4. Sellers can add new car listings through the sell page
5. Admin users can manage all listings through the admin panel

## Contributing

This is a educational project for learning web development with PHP and MySQL.

## License

This project is for educational purposes.
