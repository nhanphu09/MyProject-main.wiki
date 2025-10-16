# Sprint Meeting 1:

- Review user stories of Sprint on 22 August 2025
- OK

# Sprint Meeting 2:

## User Story 1: PHP Syntax

As a beginner PHP learner
I want to know that a PHP script always starts with <?php and ends with ?>
So that I can write valid PHP code that runs correctly.

Acceptance Criteria:

PHP code must begin with <?php tag.

PHP code must end with ?> tag (nếu cần, với file PHP thuần có thể bỏ ?>).

Code runs without syntax error in PHP interpreter.

```
$duong = "Duong";
        echo $duong . "<br>";

        $age = 19;
        if ($age > 18) {    
            echo "Du tuoi bau cu<br>";
        } else {
            echo "Khong du tuoi<br>";
        }

        $a = 5;
        $b = 10;
        $sum = $a + $b;
        echo "sum = $sum<br>";
```
<img width="513" height="162" alt="Screenshot 2025-10-16 at 12 57 31 PM" src="https://github.com/user-attachments/assets/d49196be-abfd-4064-a136-9dde3768689b" />



## User Story 2: PHP Programming Control

As a PHP programmer
I want to use programming control structures like if, else, switch, for, while, and foreach
So that I can control the flow of my application based on conditions and loops.

Acceptance Criteria:

Developer can implement conditional branching using if/else/switch.

Developer can iterate through collections with for, while, foreach.

Control structures execute correctly and produce expected output.

```
class Test extends Controller
{
    public function index()
    {
        $age = 20;
        $output = '';

        // If - else
        if ($age >= 18) {
            $output .= "Bạn đã đủ tuổi trưởng thành.";
        } else {
            $output .= "Bạn chưa đủ tuổi.";
        }

        $output .= "<br>Số từ 1 đến 5: ";
        for ($i = 1; $i <= 5; $i++) {
            $output .= $i . " ";
        }

        $colors = ["Đỏ", "Xanh", "Vàng"];
        $output .= "<br>Màu sắc: ";
        foreach ($colors as $color) {
            $output .= $color . " ";
        }

        return $output;
    }
}

## User Story 3: Methods in PHP

As a PHP developer
I want to define and use functions/methods in my code
So that I can reuse logic, keep my code modular, and improve maintainability.

Acceptance Criteria:

Functions can be defined using function keyword.

Functions accept parameters and return values correctly.

Functions can be reused multiple times within the program.

# User Story 4: PHP in Web Application Development

As a web developer
I want to integrate PHP with HTML, CSS, and databases
So that I can build dynamic and interactive web applications that respond to user input.

Acceptance Criteria:

PHP can be embedded inside HTML and executed on the server.

PHP can connect to a database (e.g., MySQL) and retrieve/store data.

The web app displays dynamic content based on user input.

Output is rendered correctly in the browser.

# Sprint Meeting 3: <Module & Review> 

## User Strong 5: Route 

### Nội dung:

- Route (định tuyến): là cách ánh xạ (mapping) một URL tới một hàm xử lý (controller/action) trong ứng dụng web.

- Trong PHP thuần: bạn có thể kiểm tra $_SERVER['REQUEST_URI'] và xử lý theo URL.

- Trong Laravel (PHP framework): có sẵn hệ thống định tuyến mạnh mẽ để map URL → Controller/Closure.

### code:

```<?php

use Illuminate\Support\Facades\Route;
use App\Http\Controllers\AuthController;
use App\Http\Controllers\HomeController;
use App\Http\Controllers\AdminController;
use App\Http\Controllers\UserController;
use App\Http\Controllers\ProductController;
use App\Http\Controllers\CartController;
use App\Http\Controllers\SearchController;

Route::get('/', function () {
    return view('welcome');
});

/* 🔐 Auth routes */
Route::get('/register', [AuthController::class, 'register'])->name('register');
Route::post('/register', [AuthController::class, 'registerSave'])->name('register.save');

Route::get('/login', [AuthController::class, 'login'])->name('login');
Route::post('/login', [AuthController::class, 'loginAction'])->name('login.action');

Route::post('/logout', [AuthController::class, 'logout'])->name('logout');

/* 👤 User routes */
Route::middleware(['auth', 'user-access:user'])->group(function () {
    Route::get('/home', [HomeController::class, 'index'])->name('home');
});

/* 🛠️ Admin routes */
Route::middleware(['auth', 'user-access:admin'])->group(function () {
    Route::get('/admin/home', [HomeController::class, 'adminHome'])->name('admin.home');
 
    Route::get('/admin/profile', [AdminController::class, 'profilepage'])->name('admin.profile');
 
    Route::prefix('/admin/products')->group(function () {
        Route::get('/', [ProductController::class, 'index'])->name('admin.products');
        Route::get('/create', [ProductController::class, 'create'])->name('admin.products.create');
        Route::post('/store', [ProductController::class, 'store'])->name('admin.products.store');
        Route::get('/show/{id}', [ProductController::class, 'show'])->name('admin.products.show');
        Route::get('/edit/{id}', [ProductController::class, 'edit'])->name('admin.products.edit');
        Route::put('/edit/{id}', [ProductController::class, 'update'])->name('admin.products.update');
        Route::delete('/destroy/{id}', [ProductController::class, 'destroy'])->name('admin.products.destroy');
    });
});

/* 🛒 Products (user view) */
Route::get('/products', [ProductController::class, 'userIndex'])->name('products.index');
Route::get('/products/{id}', [ProductController::class, 'show'])->name('products.show');
Route::get('/product/{id}', [ProductController::class, 'detail'])->name('product.detail');

/* 🛒 Cart */
Route::post('/cart/add/{id}', [CartController::class, 'addToCart'])->name('cart.add');
Route::post('/cart/update/{id}', [CartController::class, 'update'])->name('cart.update');
Route::post('/cart/remove/{id}', [CartController::class, 'remove'])->name('cart.remove');
Route::post('/cart/clear', [CartController::class, 'clear'])->name('cart.clear');
Route::get('/checkout', [CartController::class, 'checkout'])->name('checkout');
Route::get('/cart/data', [CartController::class, 'getCart'])->name('cart.data');

/* 🔍 Search */
Route::get('/search', [SearchController::class, 'search'])->name('search');
```

## User Strong 6: Controllers

### Nội dung

-Controller là lớp (class) dùng để xử lý yêu cầu (request) từ người dùng.

-Trong Laravel: Controller thường đặt trong thư mục app/Http/Controllers

### code


```<?php

namespace App\Http\Controllers;

use Illuminate\Http\Request;
use App\Models\Product; // Import model Product


class HomeController extends Controller
{

    public function __construct(){
        $this->middleware('auth');
    }
    public function index(){
        // return view('home');

         // Lấy tất cả sản phẩm từ database, sắp xếp theo ngày tạo mới nhất
         $products = Product::orderBy('created_at', 'DESC')->get();

         // Trả về view 'home' với danh sách sản phẩm
         return view('home', compact('products'));
    }

    public function adminHome(){
        return view('dashboard');
    }
}
```

## User Strong 7: View
- View là phần giao diện hiển thị cho người dùng.
- Trong Laravel, Views thường nằm trong thư mục resources/views.


# Sprint 4: ORM

## Model Database

- Model database chính là một class (lớp) trong code:

- Đại diện cho một bảng trong cơ sở dữ liệu.

- Mỗi object (instance) của model tương ứng với một dòng (record/row) trong bảng.

- Giúp bạn làm việc với dữ liệu không cần viết SQL trực tiếp, mà dùng cú pháp hướng đối tượng.

# Sprint Meeting 7
## User Story 14: Restful API (get)
### Miêu tả: 
- RESTful API là một kiểu giao tiếp giữa client và server (thường qua HTTP) tuân theo các nguyên tắc REST (Representational State Transfer)
+ Client (frontend, app di động, Postman, v.v.) gửi yêu cầu (request) đến server.
+ Server (Laravel) trả về dữ liệu (response), thường ở dạng JSON.
## User Story 15: Restful API (Post)
- Phương thức POST được dùng để tạo mới một bản ghi trong cơ sở dữ liệu (database).