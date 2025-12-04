## alx_travel_app

# The alx_travel_app project is a real-world Django application that serves as the foundation for an airbnb travel listing platform.


# ALX Travel App API

This Django REST framework API provides endpoints for managing property listings and bookings.

## Setup

1. Install Django REST framework:
```bash
pip install djangorestframework
```

2. Add to `settings.py`:
```python
INSTALLED_APPS = [
    # ...
    'rest_framework',
    'listings',
]

REST_FRAMEWORK = {
    'DEFAULT_PERMISSION_CLASSES': [
        'rest_framework.permissions.IsAuthenticatedOrReadOnly',
    ],
}
```

3. Include the API URLs in your main `urls.py`:
```python
from django.urls import path, include

urlpatterns = [
    # ...
    path('api/', include('listings.urls')),
]
```

4. Run migrations and create a superuser:
```bash
python manage.py makemigrations
python manage.py migrate
python manage.py createsuperuser
```

## API Endpoints

### Listings

- **List all listings**: `GET /api/listings/`
- **Create a listing**: `POST /api/listings/`
- **Retrieve a listing**: `GET /api/listings/{property_id}/`
- **Update a listing**: `PUT /api/listings/{property_id}/`
- **Partial update**: `PATCH /api/listings/{property_id}/`
- **Delete a listing**: `DELETE /api/listings/{property_id}/`

### Bookings

- **List all bookings**: `GET /api/bookings/`
- **Create a booking**: `POST /api/bookings/`
- **Retrieve a booking**: `GET /api/bookings/{booking_id}/`
- **Update a booking**: `PUT /api/bookings/{booking_id}/`
- **Partial update**: `PATCH /api/bookings/{booking_id}/`
- **Delete a booking**: `DELETE /api/bookings/{booking_id}/`

## Testing with Postman

### 1. Authentication
Since the API uses `IsAuthenticatedOrReadOnly`, you need to authenticate for POST, PUT, PATCH, and DELETE requests.

Add to request headers:
```
Authorization: Basic <base64_encoded_credentials>
```

Or use Django's session authentication by logging in at `/admin/` first.

### 2. Test GET Requests

**Get all listings:**
```
GET http://localhost:8000/api/listings/
```

**Get specific listing:**
```
GET http://localhost:8000/api/listings/{property_id}/
```

### 3. Test POST Requests

**Create a listing:**
```
POST http://localhost:8000/api/listings/
Content-Type: application/json

{
    "name": "Cozy Beach House",
    "description": "Beautiful beach house with ocean view",
    "location": "Malibu, CA",
    "price_per_night": "250.00"
}
```

**Create a booking:**
```
POST http://localhost:8000/api/bookings/
Content-Type: application/json

{
    "property": "{property_id}",
    "start_date": "2025-01-15",
    "end_date": "2025-01-20",
    "total_price": "1250.00",
    "status": "pending"
}
```

### 4. Test PUT Requests

**Update a listing:**
```
PUT http://localhost:8000/api/listings/{property_id}/
Content-Type: application/json

{
    "name": "Updated Beach House",
    "description": "Newly renovated beach house",
    "location": "Malibu, CA",
    "price_per_night": "300.00"
}
```

### 5. Test PATCH Requests

**Partial update a booking:**
```
PATCH http://localhost:8000/api/bookings/{booking_id}/
Content-Type: application/json

{
    "status": "confirmed"
}
```

### 6. Test DELETE Requests

**Delete a listing:**
```
DELETE http://localhost:8000/api/listings/{property_id}/
```

**Delete a booking:**
```
DELETE http://localhost:8000/api/bookings/{booking_id}/
```

## Expected Responses

### Success Responses

- **GET (list)**: 200 OK with array of objects
- **GET (detail)**: 200 OK with single object
- **POST**: 201 Created with created object
- **PUT/PATCH**: 200 OK with updated object
- **DELETE**: 204 No Content

### Error Responses

- **400 Bad Request**: Invalid data
- **401 Unauthorized**: Authentication required
- **404 Not Found**: Object doesn't exist
- **403 Forbidden**: Permission denied

## Notes

- The `host` field for listings is automatically set to the authenticated user
- The `user` field for bookings is automatically set to the authenticated user
- UUIDs are automatically generated for primary keys
- Date validation ensures `end_date` is after `start_date` for bookings
- Read-only fields: `property_id`, `booking_id`, `created_at`, `updated_at`, `host`, `user`