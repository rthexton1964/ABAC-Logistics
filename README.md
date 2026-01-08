# Logistics ABAC Application

Shipping company with fine-grained ABAC authorization

## Features

- Fine-grained ABAC authorization
- Multiple user roles: Drivers, Dispatchers, Warehouse Workers, Customers, Fleet Managers
- Resource management: Shipments, Vehicles, Routes, Delivery Confirmations
- Complete authorization decision logging
- REST API for all operations
- Policy mining support

## Running Locally

```bash
# Install dependencies
pip install -r requirements.txt

# Run the application
python app/main.py
```

The API will be available at `http://localhost:5059`

## API Endpoints

- `POST /api/users` - Create user
- `GET /api/users/:id` - Get user
- `POST /api/accounts` - Create resource
- `GET /api/accounts/:id` - Get resource
- `POST /api/transactions` - Execute action
- `GET /api/decisions` - Query decision logs
- `GET /api/decisions/statistics` - Get statistics
- `GET /api/decisions/export` - Export logs
- `GET /api/schema` - Get attribute schemas
- `GET /health` - Health check

## For Policy Mining

Access authorization decision logs at:
- `GET /api/decisions` - All decisions with full context
- `GET /api/decisions/export` - JSON export for analysis

## Deployment

Deploy to Heroku:
```bash
heroku create your-app-name
git push heroku main
```

## License

MIT
