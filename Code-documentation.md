## 1. Overview
The Personal Finance and Budgeting App is built using the Django framework for backend logic, SQLite for database management, and React for the frontend interface. The codebase follows a modular structure with clear separation between models, views, serializers, and templates, ensuring readability, scalability, and maintainability.
## 2. Project Structure
<img width="1024" height="1536" alt="image" src="https://github.com/user-attachments/assets/bc7a1e50-7d28-4bcd-8b09-8a531bf8ee6d" />

## 3. Backend Code Description
### Models
User: Uses Django’s built-in User model for authentication.

Account: Stores account details such as account name, type, and balance.

Category: Defines user-specific categories for income or expenses.

Transaction: Records all financial transactions with amount, date, and description.

Budget: Stores spending limits and calculates total spent per category.

Each model includes a __str__() method for better readability and is linked via foreign keys to maintain relationships.

### Views

Views are implemented using Django REST Framework’s APIView and ViewSet classes.
They handle CRUD operations through endpoints like:

/api/accounts/

/api/transactions/

/api/budgets/

Each view performs data validation and returns standardized JSON responses.

### Serializers

Serializers convert model instances into JSON format for frontend use and vice versa.
Example:

class TransactionSerializer(serializers.ModelSerializer):
    class Meta:
        model = Transaction
        fields = '__all__'
### URLs and Routing

Each module has its own urls.py file that maps endpoints to corresponding view functions.
The main finance/urls.py includes all app routes using Django’s include() function.
### Testing
Unit tests are implemented using Django’s TestCase framework.
Example:

class TransactionTest(TestCase):
    def test_create_transaction(self):
        response = self.client.post('/api/transactions/', data)
        self.assertEqual(response.status_code, 201)

## 4. Frontend Code Description
### Components

Login.js / Register.js: Handle user authentication via API calls.

Dashboard.js: Displays total balance and recent activity.

AddTransaction.js: Allows users to add income or expense records.

Budget.js: Shows user budgets and overspending alerts.

Report.js: Displays financial summaries in graphical form.

### API Integration

All API calls are defined in services/api.js using Axios:

export const addTransaction = (data) => axios.post('/api/transactions/', data);

### State Management

React’s useState and useEffect hooks manage state and re-render components dynamically when backend data updates.
