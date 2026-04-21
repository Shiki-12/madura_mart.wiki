# Madura Mart: The Ultimate Beginner's Guide to Our Codebase

Welcome to **Madura Mart**! If you are reading this, you are probably new to programming or new to Laravel. Don't worry, take a deep breath. 

This document is designed to explain **everything** about how this specific project works, from the ground up, using simple words and real-world analogies. By the end of this guide, you will understand what makes Madura Mart tick, how the files talk to each other, and where to look when you want to change something.

Let's dive in.

---

## 1. The Big Picture: How Does This App Work?

Imagine you are running a giant physical supermarket (Madura Mart). 
- When a customer walks in and asks, "Where is the milk?" they are talking to a **Receptionist**. 
- The Receptionist points them to a **Manager**.
- The Manager goes to the **Warehouse Worker** to fetch the milk.
- The Manager then hands the milk to the **Decorator**, who puts it in a nice bag and hands it to the customer.

In our code, this exact process happens literally every time someone clicks a link or buttons on our website. This concept is called **MVC (Model-View-Controller)**, but let's stick to our supermarket analogy:

1. **The Map / Receptionist (`Routes`)**: When a user types a URL (like `maduramart.com/products`), the Route decides who should handle this request.
2. **The Brain / Manager (`Controllers`)**: The Manager (e.g., `ProductController`) receives the request. They make the decisions: "Okay, they want products. Let me go get the products."
3. **The Memory / Warehouse Worker (`Models` & `Database`)**: The Manager asks the Worker (`Product.php` Model) to go into the actual database (the physical warehouse shelves) and grab the data.
4. **The Face / Decorator (`Views`)**: Once the Manager has the data from the Worker, they hand it to the View (e.g., `resources/views/products/index.blade.php`), which wraps it in beautiful HTML, CSS, and colors, and shows it to the user.

That's it! That is 90% of what this entire application does. It's just a constant loop of: **Route → Controller → Model → View**.

---

## 2. The Toolbox (Packages & Dependencies)

To build a supermarket, you don't chop down the trees and forge the steel yourself. You buy pre-made shelves and tools. In Laravel, we use "Packages". We keep a list of these tools in two main files: `composer.json` (for PHP tools) and `package.json` (for Frontend/Visual tools).

Here are the main tools we are using in Madura Mart:

### The PHP/Backend Tools (`composer.json`):
- **laravel/framework (v12.0)**: The core engine. This gives us all the Receptionists, Managers, and Warehouse Workers out of the box. 
- **orangehill/iseed**: A cool tool that allows us to reverse-engineer our database and turn it into "Seeders" (scripts that automatically insert fake or starting data into our database).
- **phpunit/phpunit & pestphp**: These are testing tools. They are like health inspectors that automatically test our code to make sure nothing is broken.

### The Frontend Tools (`package.json`):
- **TailwindCSS (v4.0)**: Our styling wizard. Instead of writing thousands of lines of complicated CSS, Tailwind lets us style buttons by just writing words like `bg-blue-500` (make background blue) or `font-bold`.
- **Vite**: The delivery truck. It takes all of our CSS and JavaScript, squishes them down so they are super fast, and delivers them to the user's browser.
- **Axios**: The messenger bird. It allows our website to send data to the server in the background without refreshing the whole page.

---

## 3. The Map (Routes)

Where do we define the Receptionist's rules? Inside the `routes/web.php` file. This is the master map of our application.

If you open `routes/web.php`, you will see it is divided into different "Areas" using something called **Middleware**. 

> **Analogy:** Middleware is like a security guard at a club. Before you can enter the VIP room, the guard checks your ID. If you don't have the VIP pass, they kick you out. In our app, Middleware checks if you are logged in, or if you are an Admin, before letting you see certain pages.

Here is how Madura Mart is mapped out:

* **Area Publik (Guests / Everyone):**
  - `Route::get('/', ...)`: The main storefront landing page (`/`). Anyone can see this without logging in.
  - `Route::get('/login', ...)` & `Route::post('/login', ...)`: The pages to log in or register as a buyer or courier.

* **Area Authenticated (Logged In Users):**
  - `Route::get('/profile', ...)`: Once logged in, anyone can view their profile.

* **Area Admin & Owner (The Backoffice):** (Protected by `role:owner,admin` guard)
  - `Route::resource('products', ProductController::class)`: This single line creates all the URLs needed for Admins to view, create, edit, and delete products. 
  - `Route::resource('orders', OrderController::class)`: To manage customer orders.
  - `Route::resource('distributors', DistributorController::class)`: To manage suppliers.
  - `Route::get('/reports/sale', ...)`: To view sales reports.

* **Area Khusus Kurir (Courier App):** (Protected by `role:courier` guard)
  - `Route::get('/courier', ...)`: A special workspace just for delivery drivers to see what orders they need to ship.

---

## 4. The Brain (Controllers & Logic)

The "Managers" live inside the `app/Http/Controllers/` folder. Whenever a Route is triggered, it calls a Controller to do the heavy lifting.

Let's look at a very important manager: **`ProductController.php`**.

What does `ProductController` do?
1. **`index()` method**: This method is called when an Admin visits the Products page. It checks if the user searched for something or applied a filter (like "Show me only Active items"). Then it asks the Model for those products, and returns the `products.index` View.
2. **`store()` method**: When an Admin fills out the "Add New Product" form and hits submit, this method is called. 
   - First, it does **Validation** (makes sure the Admin actually typed a name, and the price is a real number). 
   - Second, it saves the uploaded picture to a `product-images` folder.
   - Finally, it tells the Product Model to save this new item into the database.
3. **`destroy()` method**: Called when an Admin clicks delete. It finds the product, deletes its picture from the server so we don't waste storage space, and then deletes the product from the database.

Other critical managers include the `OrderController` (handles assigning couriers to orders) and the `AuthController` (handles the complex logic of checking passwords and logging people in).

---

## 5. The Memory (Database & Models)

Our application remembers things using a Database (tables containing rows and columns, like Excel). But inside our code, we interact with the Database using **Models**, which live in `app/Models/`.

> **Analogy:** Instead of writing raw, ugly database queries like `SELECT * FROM products WHERE stock > 0`, we just talk to our Model in plain PHP: `Product::where('stock', '>', 0)->get();`. This system is called an **ORM (Object-Relational Mapper)**.

### Our Main Tables & Models:
- **`User`**: Stores everyone (Owners, Admins, Couriers, and Customers). We differentiate them using a `role` column.
- **`Product`**: Stores the items we sell. It has columns like `serial_number`, `name`, `price`, and `stock`.
- **`Distributor`**: The external companies that supply our products. 
- **`Order` & `OrderItem`**: When a customer buys something, an `Order` is created (like a receipt summary: Total $50). The `OrderItem` stores the individual details (e.g., 2 milks, 1 bread).

### Relationships (Connecting the dots):
Models are smart enough to know how they connect to each other. 
If you look inside `app/Models/Order.php`, you will see:
```php
public function user() {
    return $this->belongsTo(User::class, 'user_id');
}
public function courier() {
    return $this->belongsTo(User::class, 'courier_id');
}
```
This means an Order *belongs to* a specific Customer (`user`), and it also *belongs to* a specific Delivery Driver (`courier`). Because we set this up, in our Views we can easily type `$order->courier->name` to print the name of the driver!

To create the structures of these database tables, we use **Migrations** (located in `database/migrations/`). Migrations are like blueprints for our database. If we run `php artisan migrate`, Laravel reads the blueprints and physically builds the tables for us.

---

## 6. The Face (Views)

The Views are what the user actually sees on their screen. They live in `resources/views/`.

We use a templating engine called **Blade** (hence the file extension `.blade.php`). Blade is just HTML mixed with superpower PHP tags.

> **Analogy:** Imagine a generic name tag template. It says "Hello, my name is [NAME]". Blade allows us to write that template once, and dynamically swap out `[NAME]` with real data from the Controller.

For example, in `resources/views/orders/index.blade.php`:
```blade
@foreach($orders as $order)
    <tr>
        <td>{{ $order->invoice_number }}</td>
        <td>{{ $order->user->name }}</td>
        <td>{{ $order->status }}</td>
    </tr>
@endforeach
```
This loop (`@foreach`) will generate a new table row `<tr>` for every single order in our database. `{{ ... }}` is Blade's way of securely printing data to the screen. By wrapping our CSS inside Tailwind tags, we make sure those tables look stunning (like `class="px-4 py-2 bg-white rounded-lg"`).

---

## 7. Step-by-Step Feature Walkthrough

To cement all this knowledge, let's trace exactly what happens when two common things occur in Madura Mart.

### Scenario A: An Admin Adds a New Product
1. **The Click:** The Admin clicks the "Add Product" button. Their browser asks for the URL `/products/create`.
2. **The Route:** `routes/web.php` sees the request for `/products/create`. It checks the security guard (Middleware) and sees the user is an Admin. It tells `ProductController@create` to handle it.
3. **The Controller (Show Form):** The `create()` method in `ProductController` grabs the list of `Distributors` from the database so the Admin can choose one from a dropdown. It passes this data to the `products.create` View.
4. **The View:** The Admin sees an HTML form on their screen. They type in "Indomie Goreng", set the price to 3000, and click "Save". 
5. **The Post Route:** Clicking "Save" sends a hidden package of data (a POST request) back to `/products`. `routes/web.php` routes this to `ProductController@store`.
6. **The Controller (Save Data):** The `store()` method receives the data. It checks if the `serial_number` is unique. It sees an image was uploaded, saves it to `product-images`, and finally runs `Product::create([...])`.
7. **The Database:** The `Product` model writes a brand new row in the `products` table in our SQL database.
8. **The Finish:** The Controller redirects the Admin back to the main products page with a green pop-up: "Produk berhasil ditambahkan."

### Scenario B: Assigning a Courier to an Order
1. **The Context:** A customer has purcased something and an `Order` exists with the status `pending`.
2. **The Action:** The Admin views the order and selects "Budi the Courier" from a dropdown list to deliver it, then hits "Update Status".
3. **The Route:** The browser sends a PUT request to `/orders/{id}`. `routes/web.php` maps this to `OrderController@update`.
4. **The Controller:** `OrderController` receives the request. It looks at the data array:
   ```php
   if ($request->has('courier_id')) {
       $data['courier_id'] = $request->courier_id;
       if ($order->status == 'pending') {
           $data['status'] = 'processed';
       }
   }
   $order->update($data);
   ```
5. **The Logic Explained:** The Controller says, "Ah, the Admin picked a courier! Let me save the `courier_id` to this Order. Oh, and since the order was pending, I will automatically bump its status to 'processed' so everyone knows it is being handled."
6. **The Result:** The database is updated. Next time Budi the Courier logs into his special `/courier` dashboard, he will see this order assigned to him because his dashboard only looks for orders where `courier_id` matches his own ID!

---

---

## 8. Deep Dive: Project File Structure

Let's explore the actual folders and files on your computer to understand the complete anatomy:

### Root Level Files
- **`composer.json`**: A manifest file listing all PHP dependencies (like a shopping list for backend packages). When you run `composer install`, it reads this file and downloads all required packages into the `vendor/` folder.
- **`package.json`**: Same concept but for JavaScript/Node.js packages (TailwindCSS, Vite, etc.). Run `npm install` to download everything.
- **`vite.config.js`**: Vite is our build tool. This file tells Vite where to find our CSS and JavaScript, and how to bundle them for production.
- **`phpunit.xml`**: Configuration for automated testing. Tells PHPUnit where to look for test files.
- **`artisan`**: A magical script file. It's a command-line tool that lets you run Laravel commands like `php artisan migrate`, `php artisan make:model`, etc.

### The `app/` Folder (Your Application Code)

#### `app/Http/Controllers/`
This is where all the "Managers" live. Each Controller is a PHP class that handles specific business logic.

**Common Controllers in Madura Mart:**
- **`ProductController.php`**: 
  - `index()` - Show all products (possibly with filters)
  - `create()` - Show the "Add New Product" form
  - `store()` - Save the new product to database
  - `show($id)` - Display a single product's details
  - `edit($id)` - Show the edit form for a product
  - `update($id)` - Save changes to an existing product
  - `destroy($id)` - Delete a product

- **`OrderController.php`**: Manages customer orders, assignment of couriers, status changes.
- **`DistributorController.php`**: Manages supplier/distributor information.
- **`AuthController.php`**: Handles user login, registration, and logout.
- **`CourierController.php`**: Special dashboard for delivery drivers.

#### `app/Http/Middleware/`
Middleware are like security checkpoints. They run *before* your Controller, checking if the user is authenticated, has the right role, etc.

**Common Middleware in Madura Mart:**
- **`Authenticate.php`**: Checks if user is logged in. If not, redirects to login page.
- **`Role.php` or similar**: Checks if user has the correct role (e.g., `role:admin,owner`). If not, denies access.
- **`CORS.php`**: Handles Cross-Origin Resource Sharing for API requests.

#### `app/Models/`
These are the "Warehouse Workers" that communicate with the database. Each Model represents a table.

**Key Models & Their Relationships:**

1. **`User.php`**
   - Represents all users: Admins, Owners, Couriers, and Customers
   - Distinguishes them using a `role` column
   - Relationships:
     - `orders()` - Orders created by this user (as customer)
     - `deliveries()` - Deliveries assigned to this courier
     - `purchases()` - Purchases made by this user as a business buyer

2. **`Product.php`**
   - Represents items for sale
   - Columns: `serial_number`, `name`, `description`, `price`, `stock`, `image_path`, etc.
   - Relationships:
     - `distributor()` - Which supplier provides this product
     - `saleDetails()` - All sales containing this product

3. **`Order.php`**
   - Represents a customer purchase order
   - Columns: `invoice_number`, `user_id`, `courier_id`, `status`, `total_amount`, `delivery_address`, etc.
   - Statuses: `pending` → `processed` → `shipped` → `delivered`
   - Relationships:
     - `user()` - The customer who placed the order
     - `courier()` - The delivery driver assigned
     - `orderItems()` - Individual products in this order
     - `delivery()` - Delivery tracking info

4. **`OrderItem.php`**
   - The line items of an Order (e.g., 2x Milk, 1x Bread)
   - Columns: `order_id`, `product_id`, `quantity`, `unit_price`, `subtotal`
   - Relationships:
     - `order()` - The parent Order
     - `product()` - The product being ordered

5. **`Purchase.php`** (Business-to-Business)
   - When the shop buys stock from distributors
   - Columns: `invoice_number`, `distributor_id`, `total_cost`, `status`, etc.
   - Relationships:
     - `distributor()` - Which supplier we bought from
     - `purchaseDetails()` - Individual items purchased

6. **`PurchaseDetail.php`**
   - Line items of a Purchase
   - Columns: `purchase_id`, `product_id`, `quantity`, `unit_cost`, `subtotal`
   - Relationships:
     - `purchase()` - Parent purchase
     - `product()` - What we bought

7. **`Distributor.php`**
   - External suppliers
   - Columns: `name`, `contact_person`, `phone`, `email`, `address`, etc.
   - Relationships:
     - `products()` - All products this distributor supplies
     - `purchases()` - All purchase orders from this distributor

8. **`Sale.php`** (Internal Sales Transactions)
   - Records of individual sales to customers
   - Similar to Order but used for reporting/analytics
   - Columns: `invoice_number`, `total_amount`, `payment_status`, `created_at`
   - Relationships:
     - `saleDetails()` - Individual items sold

9. **`SaleDetail.php`**
   - Line items in a Sale
   - Columns: `sale_id`, `product_id`, `quantity`, `price`, `subtotal`

10. **`Delivery.php`**
    - Tracks delivery status and tracking
    - Columns: `order_id`, `courier_id`, `status`, `estimated_delivery`, `actual_delivery`
    - Relationships:
      - `order()` - The order being delivered
      - `courier()` - The driver delivering it

11. **`Expedition.php`**
    - Possibly represents shipping/logistics companies
    - Relationships:
      - `deliveries()` - Deliveries handled by this expediter

#### `app/Providers/`
Providers are "setup scripts" that run when your app boots up.

- **`AppServiceProvider.php`**: Register global services, bindings, and configurations for your entire application.
- Other providers auto-register things like authentication, caching, etc.

### The `routes/` Folder

#### `routes/web.php`
The master map of your entire website. All URLs are defined here.

**Structure Example:**
```php
// Public routes (no login needed)
Route::get('/', [HomeController::class, 'index']);
Route::get('/login', [AuthController::class, 'showLogin']);
Route::post('/login', [AuthController::class, 'login']);

// Protected routes (login required)
Route::middleware('auth')->group(function () {
    Route::get('/profile', [ProfileController::class, 'show']);
    
    // Admin only routes
    Route::middleware('role:admin,owner')->group(function () {
        Route::resource('products', ProductController::class);
        Route::resource('orders', OrderController::class);
        Route::get('/reports/sales', [ReportController::class, 'sales']);
    });
    
    // Courier only routes
    Route::middleware('role:courier')->group(function () {
        Route::get('/courier/dashboard', [CourierController::class, 'dashboard']);
        Route::post('/courier/delivery/{id}/complete', [CourierController::class, 'completeDelivery']);
    });
});
```

#### `routes/console.php`
Defines artisan commands for running scheduled tasks or utilities from the command line.

### The `database/` Folder

#### `database/migrations/`
These are like version-controlled blueprints for your database tables.

**How Migrations Work:**
1. Each migration file has a `up()` method (creates the table/changes) and a `down()` method (reverts).
2. When you run `php artisan migrate`, Laravel executes all migrations that haven't been run yet.
3. If you run `php artisan migrate:rollback`, it runs the `down()` methods to revert changes.

**Example Migration Structure:**
```php
Schema::create('products', function (Blueprint $table) {
    $table->id();
    $table->string('serial_number')->unique();
    $table->string('name');
    $table->text('description')->nullable();
    $table->decimal('price', 10, 2);
    $table->integer('stock')->default(0);
    $table->string('image_path')->nullable();
    $table->foreignId('distributor_id')->constrained('distributors');
    $table->timestamps(); // created_at, updated_at
});
```

#### `database/factories/`
Factories generate fake/dummy data for testing or development.

**Example Usage:**
```php
// In a test file
$products = Product::factory()->count(10)->create();
// Creates 10 fake products with random data
```

Each Factory defines how to generate random values for each column, making testing easy.

#### `database/seeders/`
Seeders populate your database with initial data (categories, default users, etc.).

**Usage:**
```bash
php artisan db:seed  // Runs all seeders
php artisan db:seed --class=ProductSeeder  // Run specific seeder
```

### The `resources/` Folder

#### `resources/views/`
All your Blade templates (HTML files with PHP logic).

**Typical Structure:**
```
resources/views/
├── layouts/
│   └── app.blade.php          # Main layout wrapper
├── products/
│   ├── index.blade.php        # List all products
│   ├── create.blade.php       # Create form
│   ├── edit.blade.php         # Edit form
│   └── show.blade.php         # Single product detail
├── orders/
│   ├── index.blade.php
│   ├── show.blade.php
│   └── assign-courier.blade.php
├── auth/
│   ├── login.blade.php
│   └── register.blade.php
└── courier/
    └── dashboard.blade.php    # Courier's special view
```

#### `resources/css/` & `resources/js/`
Raw CSS and JavaScript files before Vite processes them.
- `app.css` - Main stylesheet (imported into Blade templates)
- `app.js` - Main JavaScript file

Vite compiles and minifies these into optimized files in `public/build/`.

### The `config/` Folder

Configuration files for different aspects:

- **`app.php`**: Application name, timezone, locale, service providers
- **`database.php`**: Database connection settings (MySQL, SQLite, etc.)
- **`auth.php`**: Authentication guards and password reset settings
- **`mail.php`**: Email configuration
- **`queue.php`**: Job queue settings (for background tasks)
- **`cache.php`**: Caching driver (Redis, Memcached, file-based)
- **`session.php`**: Session storage and timeout settings

### The `public/` Folder

Files served directly to users' browsers (not through Laravel).

- **`index.php`**: The entry point. All web requests go through this file first.
- **`build/`**: Compiled/minified CSS and JavaScript from Vite
- **`storage/`**: Symlink to `storage/app/public/` for user-uploaded files (images, documents)
- **`images/`**: Static images used by your app
- **`layout/assets/`**: Additional static assets

### The `storage/` Folder

Not exposed to the web. Used internally for:

- **`app/`**: User uploads, generated files
- **`logs/`**: Application error logs (check these when debugging!)
- **`framework/`**: Cache, sessions, and temporary files

### The `tests/` Folder

Automated tests to ensure your code works correctly.

- **`Feature/`**: Tests for full features (e.g., "Can an admin delete a product?")
- **`Unit/`**: Tests for individual functions/methods
- **`TestCase.php`**: Base test class

**Example Test:**
```php
public function test_admin_can_create_product()
{
    $admin = User::factory()->create(['role' => 'admin']);
    $response = $this->actingAs($admin)
        ->post('/products', [
            'name' => 'Test Product',
            'price' => 10000,
        ]);
    $this->assertDatabaseHas('products', ['name' => 'Test Product']);
}
```

---

## 9. How to Extend the Application

### Adding a New Feature (Step-by-Step)

Let's say you want to add a "Categories" feature to organize products.

#### Step 1: Create the Migration
```bash
php artisan make:migration create_categories_table
```
Edit the migration file to define the table:
```php
Schema::create('categories', function (Blueprint $table) {
    $table->id();
    $table->string('name')->unique();
    $table->text('description')->nullable();
    $table->timestamps();
});
```

Then modify the `products` migration to add a foreign key:
```php
$table->foreignId('category_id')->constrained('categories');
```

#### Step 2: Run the Migration
```bash
php artisan migrate
```

#### Step 3: Create the Model
```bash
php artisan make:model Category
```
Edit `app/Models/Category.php`:
```php
class Category extends Model {
    public function products() {
        return $this->hasMany(Product::class);
    }
}
```

Update `app/Models/Product.php`:
```php
class Product extends Model {
    public function category() {
        return $this->belongsTo(Category::class);
    }
}
```

#### Step 4: Create the Controller
```bash
php artisan make:controller CategoryController
```

Add methods like `index()`, `create()`, `store()`, `edit()`, `update()`, `destroy()`.

#### Step 5: Add Routes
In `routes/web.php`:
```php
Route::middleware('role:admin,owner')->group(function () {
    Route::resource('categories', CategoryController::class);
});
```

#### Step 6: Create Views
- `resources/views/categories/index.blade.php`
- `resources/views/categories/create.blade.php`
- `resources/views/categories/edit.blade.php`

#### Step 7: Update Product Views
Modify product creation/editing views to include a category dropdown:
```blade
<select name="category_id">
    @foreach($categories as $category)
        <option value="{{ $category->id }}">{{ $category->name }}</option>
    @endforeach
</select>
```

---

## 10. Common Workflows & Patterns

### Workflow A: Creating a New Record with Relationships

**Scenario:** Admin creates a new Product (which belongs to a Distributor)

**In the Controller's `store()` method:**
```php
public function store(Request $request)
{
    // Validation
    $validated = $request->validate([
        'serial_number' => 'required|unique:products',
        'name' => 'required|string',
        'price' => 'required|numeric|min:0',
        'distributor_id' => 'required|exists:distributors,id',
    ]);
    
    // Create the product
    Product::create($validated);
    
    // Redirect with success message
    return redirect()->route('products.index')
        ->with('success', 'Product created successfully!');
}
```

**In the View:**
```blade
<form action="{{ route('products.store') }}" method="POST" enctype="multipart/form-data">
    @csrf
    
    <input type="text" name="serial_number" required>
    <input type="text" name="name" required>
    <input type="number" name="price" step="0.01" required>
    
    <select name="distributor_id" required>
        @foreach($distributors as $distributor)
            <option value="{{ $distributor->id }}">{{ $distributor->name }}</option>
        @endforeach
    </select>
    
    <button type="submit">Save Product</button>
</form>
```

### Workflow B: Updating Status with Business Logic

**Scenario:** Admin assigns a courier to an order and updates its status

**In the Controller:**
```php
public function update(Request $request, Order $order)
{
    $request->validate([
        'courier_id' => 'nullable|exists:users,id,role,courier',
        'status' => 'in:pending,processed,shipped,delivered',
    ]);
    
    // Update courier if provided
    if ($request->filled('courier_id')) {
        $order->update(['courier_id' => $request->courier_id]);
        
        // Auto-update status if transitioning from pending
        if ($order->status === 'pending') {
            $order->update(['status' => 'processed']);
            // Maybe send notification to courier here
        }
    }
    
    // Update status if explicitly provided
    if ($request->filled('status')) {
        $order->update(['status' => $request->status]);
    }
    
    return back()->with('success', 'Order updated!');
}
```

### Workflow C: Querying with Relationships

**In a Controller or View:**
```php
// Get all orders with their customers and couriers loaded
$orders = Order::with('user', 'courier', 'orderItems.product')
    ->where('status', '!=', 'delivered')
    ->paginate(15);

// In the View:
@foreach($orders as $order)
    <tr>
        <td>{{ $order->invoice_number }}</td>
        <td>{{ $order->user->name }}</td>  <!-- Loaded via relationship -->
        <td>{{ $order->courier?->name ?? 'Unassigned' }}</td>
        <td>
            @foreach($order->orderItems as $item)
                {{ $item->product->name }} x{{ $item->quantity }}<br>
            @endforeach
        </td>
    </tr>
@endforeach
```

---

## 11. Debugging & Troubleshooting

### Common Issues & Solutions

#### Issue: "Class not found" Error
**Cause:** Namespace mismatch or file not in the right folder.
**Solution:** 
- Ensure class name matches filename (e.g., `ProductController` in `ProductController.php`)
- Check that imports are correct: `use App\Models\Product;`
- Run `composer dump-autoload` to refresh class map

#### Issue: "SQLSTATE[HY000]: General error: 1215"
**Cause:** Foreign key constraint error during migration.
**Solution:**
- Ensure the referenced table is created BEFORE the referencing table
- Migrations are named with timestamps to run in order. Check the date prefixes.
- Run migrations step-by-step: `php artisan migrate --step`

#### Issue: "Unauthorized" or 403 Error
**Cause:** Middleware is blocking access (wrong role, not authenticated).
**Solution:**
- Check user's `role` column value
- Verify middleware is applied correctly in `routes/web.php`
- In browser DevTools, check the user's session/cookies

#### Issue: Data Not Saving to Database
**Cause:** Mass assignment protection or validation failure.
**Solution:**
- In your Model, ensure the column is in the `$fillable` array:
  ```php
  class Product extends Model {
      protected $fillable = ['name', 'price', 'distributor_id'];
  }
  ```
- Check validation errors: `$validator->errors()`

#### Issue: N+1 Query Problem (Slow Page Load)
**Cause:** Loading related data inside loops instead of eager loading.
**Wrong:**
```php
$orders = Order::all();
foreach ($orders as $order) {
    echo $order->user->name;  // Queries database 100+ times!
}
```
**Right:**
```php
$orders = Order::with('user')->get();
foreach ($orders as $order) {
    echo $order->user->name;  // Only 2 queries total!
}
```

### Debugging Tools

1. **Check Logs:** `storage/logs/laravel.log` contains all errors
2. **Laravel Debugbar:** Useful package for seeing queries, timing, etc.
3. **`dd()` function:** Debug and dump - halts execution and prints variable
   ```php
   dd($order);  // Print order and stop execution
   ```
4. **`Log::info()` or `Log::error()`:**
   ```php
   Log::info('Order status updated', ['order_id' => $order->id, 'status' => $order->status]);
   ```
5. **Database Browser:** Use tools like TablePlus or phpMyAdmin to inspect tables directly

---

## 12. Best Practices for Madura Mart Development

### 1. Always Validate Input
```php
$validated = $request->validate([
    'name' => 'required|string|max:255',
    'price' => 'required|numeric|min:0',
    'stock' => 'required|integer|min:0',
]);
```

### 2. Use Relationships, Not Raw Queries
**Instead of:**
```php
$userId = $order->user_id;
$user = User::where('id', $userId)->first();
```
**Do this:**
```php
$user = $order->user;  // Eloquent relationship
```

### 3. Use Soft Deletes for Important Data
Don't permanently delete users or orders. Use soft deletes:
```php
class Order extends Model {
    use SoftDeletes;
}
```
This keeps data in the database but marks it as deleted.

### 4. Always Check Authorization
```php
// In Controller
$this->authorize('delete', $product);  // User must own/be admin

// Or in middleware
Route::middleware('role:admin,owner')->group(function () { ... });
```

### 5. Keep Business Logic in Models, Not Controllers
**Bad (logic in controller):**
```php
$order->status = ($order->status === 'pending') ? 'processed' : $order->status;
```
**Good (logic in model):**
```php
// In Order.php Model
public function markAsProcessed() {
    if ($this->status === 'pending') {
        $this->status = 'processed';
        $this->save();
    }
}

// In Controller
$order->markAsProcessed();
```

### 6. Use Scopes for Common Queries
```php
// In Product.php Model
public function scopeActive($query) {
    return $query->where('stock', '>', 0);
}

// In Controller
$products = Product::active()->get();  // Much cleaner!
```

### 7. Handle Errors Gracefully
```php
try {
    $order->update($data);
    return redirect()->with('success', 'Order updated!');
} catch (\Exception $e) {
    Log::error('Error updating order', ['error' => $e->getMessage()]);
    return redirect()->with('error', 'Failed to update order.');
}
```

---

## 13. Common Commands Reference

```bash
# Create new resources
php artisan make:model Product                    # Create Model
php artisan make:model Product -m                # Model + Migration
php artisan make:controller ProductController    # Create Controller
php artisan make:migration create_products_table # Create Migration
php artisan make:seeder ProductSeeder            # Create Seeder
php artisan make:factory ProductFactory          # Create Factory
php artisan make:middleware RoleMiddleware       # Create Middleware

# Database commands
php artisan migrate                   # Run all migrations
php artisan migrate:rollback         # Undo last migration batch
php artisan migrate --fresh          # Drop all and re-run migrations
php artisan db:seed                  # Run all seeders
php artisan tinker                   # Interactive shell to test code

# Serving & Debugging
php artisan serve                    # Start dev server (http://localhost:8000)
php artisan tail                     # Watch log in real-time
php artisan route:list               # Show all defined routes

# Caching & Optimization
php artisan cache:clear              # Clear all caches
php artisan config:cache             # Cache configuration
composer dump-autoload               # Refresh class autoloader
```

---

## 14. Quick Reference: MVC Flow

```
User Action (Click a button)
    ↓
URL/Route Triggered (routes/web.php)
    ↓
Route → Controller Method
    ↓
Controller Validates & Retrieves Data (Model → Database)
    ↓
Controller Passes Data to View
    ↓
View Renders HTML & Shows to User
    ↓
Page Displays in Browser
```

---

## 15. Performance & Security Considerations

### Security
- **Never trust user input:** Always validate with `$request->validate()`
- **Use prepared queries:** Eloquent does this automatically (avoid raw SQL)
- **Encrypt sensitive data:** Use Laravel's encryption for passwords, API keys
- **CSRF Protection:** Blade forms include `@csrf` to prevent cross-site attacks
- **SQL Injection:** Eloquent ORM prevents this automatically

### Performance
- **Eager load relationships:** Use `with()` to avoid N+1 queries
- **Paginate large datasets:** `Product::paginate(15)` instead of `->get()`
- **Cache frequently accessed data:** Use Redis or file cache
- **Index database columns:** Add indexes to columns used in WHERE clauses
- **Lazy load when appropriate:** Only load what you need

---

## Conclusion

And there you have it! You now know the anatomy of Madura Mart in comprehensive detail:

- **Routes** map the URLs to controllers.
- **Controllers** handle business logic and orchestration.
- **Models** communicate with the database and define relationships.
- **Views** render beautiful HTML with Blade templating.
- **Migrations** version-control your database structure.
- **Factories & Seeders** generate test data.
- **Middleware** provides security and request filtering.

Whenever you want to add a new feature:
1. Create a Migration to update the database
2. Create a Model (if new table)
3. Create a Controller with CRUD methods
4. Add Routes
5. Create Views

Follow the patterns, respect relationships, validate input, and keep your code organized. (if you still don't understand, maybe you could consider becoming a VTuber or a construction worker.)
