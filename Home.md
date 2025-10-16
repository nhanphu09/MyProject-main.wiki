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
```

<img width="536" height="190" alt="Screenshot 2025-10-16 at 12 59 45 PM" src="https://github.com/user-attachments/assets/125d53e4-8812-439b-bf7d-dbbf36697580" />


## User Story 3: Methods in PHP

As a PHP developer
I want to define and use functions/methods in my code
So that I can reuse logic, keep my code modular, and improve maintainability.

Acceptance Criteria:

Functions can be defined using function keyword.

Functions accept parameters and return values correctly.

Functions can be reused multiple times within the program.

```
class Test extends Controller
{
    public function index()
    {
        $age = 20;
        $output = '';

        // If - else
        if ($age >= 18) {
            $output .= "Bạn đã đủ tuổi trưởng thành.<br>";
        } else {
            $output .= "Bạn chưa đủ tuổi.<br>";
        }

        // Vòng lặp for
        $output .= "Số từ 1 đến 5: ";
        for ($i = 1; $i <= 5; $i++) {
            $output .= $i . " ";
        }
        $output .= "<br>";

        // Foreach
        $colors = ["Đỏ", "Xanh", "Vàng"];
        $output .= "Màu sắc: ";
        foreach ($colors as $color) {
            $output .= $color . " ";
        }
        $output .= "<br>";

        // Dùng Calculator
        $calc = new Calculator();
        $output .= "5 + 3 = " . $calc->add(5, 3) . "<br>";
        $output .= "5 - 3 = " . $calc->subtract(5, 3);

        return $output;
    }
}

class Calculator {
    public function add($a, $b) {
        return $a + $b;
    }

    public function subtract($a, $b) {
        return $a - $b;
    }
}
```
<img width="635" height="245" alt="Screenshot 2025-10-16 at 9 13 07 AM" src="https://github.com/user-attachments/assets/381a3f2b-64bc-498c-8b32-a4170c55136c" />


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

<img width="960" height="1280" alt="485910221-7b483c8e-1ab5-408e-8b86-efc4c5222d91" src="https://github.com/user-attachments/assets/50a44fa0-67da-4fc8-933b-1eca6207fbb9" />


### code:
route/wep.php
```
use Illuminate\Support\Facades\Route;
use App\Http\Controllers\HomeController;
use App\Http\Controllers\ProductController;
use App\Http\Controllers\AuthController;
use App\Http\Controllers\AdminController;
use App\Http\Controllers\CartController;
use App\Http\Controllers\SearchController;

Route::get('/', [HomeController::class, 'index'])->name('home');

// Đăng nhập / đăng ký
Route::get('/login', [AuthController::class, 'showLogin'])->name('login');
Route::post('/login', [AuthController::class, 'login']);
Route::get('/register', [AuthController::class, 'showRegister'])->name('register');
Route::post('/register', [AuthController::class, 'register']);
Route::get('/logout', [AuthController::class, 'logout'])->name('logout');

// Quản lý sản phẩm
Route::get('/products', [ProductController::class, 'index'])->name('products.index');
Route::get('/products/{id}', [ProductController::class, 'detail'])->name('products.detail');
Route::get('/products/{id}/edit', [ProductController::class, 'edit'])->name('products.edit');
Route::post('/products/{id}', [ProductController::class, 'update'])->name('products.update');

// Giỏ hàng
Route::get('/cart', [CartController::class, 'index'])->name('cart');
Route::post('/cart/add/{id}', [CartController::class, 'add'])->name('cart.add');

// Trang admin
Route::middleware(['auth', 'userAccess:admin'])->group(function () {
    Route::get('/admin', [AdminController::class, 'index'])->name('admin.dashboard');
    Route::get('/admin/products', [AdminController::class, 'manageProducts'])->name('admin.products');
});

// Tìm kiếm
Route::get('/search', [SearchController::class, 'search'])->name('search');

```

## User Strong 6: Controllers

### Nội dung

-Controller là lớp (class) dùng để xử lý yêu cầu (request) từ người dùng.

-Trong Laravel: Controller thường đặt trong thư mục app/Http/Controllers

### code
Http/Controllers/HomeController.php

```
<?php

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

### code:
home.blade.php
```
@extends('layouts.user')

@section('title', 'Home')

<link rel="stylesheet" href="{{ asset('css/home.css') }}">

@section('contents')

<main class="container">
    @if(isset($query))
        <h2 class="text-lg font-semibold mb-4">Kết quả tìm kiếm cho: "{{ $query }}"</h2>
    @endif

    <div class="product-grid">
        @if($products->count() > 0)
            @foreach($products as $product)
                <div class="product-card">
                    <div class="product-image-container">
                        <img src="{{ asset('storage/' . $product->image_url) }}" alt="{{ $product->title }}" class="product-image">
                    </div>

                    <div class="product-content">
                        <h2 class="product-title">{{ $product->title }}</h2>
                        <p class="product-price">{{ number_format($product->price, 0, ',', '.') }} VNĐ</p>
                        <div class="product-actions">
                            <a href="{{ route('product.detail', ['id' => $product->id]) }}" class="btn-detail">
                                <i class="fas fa-eye"></i> View Details
                            </a>  
                            <button type="submit" class="btn-cart">
                                <i class="fas fa-shopping-cart"></i> Add to Cart
                            </button>        
                        
                            
                        </div>
                    </div>
                </div>
            @endforeach
        @else
            <p class="no-products">Không tìm thấy sản phẩm nào.</p>
        @endif
    </div>
</main>
<script>
    function addToCart(productId) {
        fetch(`/cart/add/${productId}`, { method: 'POST', headers: { 'X-CSRF-TOKEN': '{{ csrf_token() }}' } })
        .then(response => response.json())
        .then(data => {
            if (data.success) {
                updateCartUI();
                alert('Sản phẩm đã được thêm vào giỏ hàng!');
            }
        });
    }

    function updateCart(formElement) {
    let formData = new FormData(formElement);
    let actionUrl = formElement.action;

    fetch(actionUrl, {
        method: "POST",
        body: formData,
        headers: { "X-CSRF-TOKEN": '{{ csrf_token() }}' }
    })
    .then(response => response.json())
    .then(data => {
        if (data.success) {
            updateCartUI();
            setTimeout(() => { Alpine.store('cart').openCart = true; }, 100);
        }
    });
}

</script>

@endsection
```

# Sprint Meeting 4: ORM

## User Story 8: Model Database

- Model database chính là một class (lớp) trong code:

- Đại diện cho một bảng trong cơ sở dữ liệu.

- Mỗi object (instance) của model tương ứng với một dòng (record/row) trong bảng.

- Giúp bạn làm việc với dữ liệu không cần viết SQL trực tiếp, mà dùng cú pháp hướng đối tượng.
```
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;

class Product extends Model
{
    use HasFactory;

    protected $fillable = [
        'title',
        'price',
        'image_url'
    ];
}
```
Table: product(title, price, image_url).

## User Story 9:
```
php artisan key:generate
php artisan migrate
php artisan db:seed
```
<img width="503" height="187" alt="Screenshot 2025-10-16 at 2 03 44 PM" src="https://github.com/user-attachments/assets/a83d147a-f121-491c-9861-252aba497aaf" />

## User story 10: CURD
Định nghĩa CRUD là viết tắt của bốn thao tác cơ bản khi làm việc với cơ sở dữ liệu hoặc một hệ thống lưu trữ dữ liệu:
+ C – Create: Tạo mới (ví dụ: thêm bản ghi vào bảng, thêm người dùng mới).
+ R – Read: Đọc, truy vấn dữ liệu (ví dụ: lấy danh sách sinh viên từ bảng).
+ U – Update: Cập nhật, chỉnh sửa dữ liệu đã có (ví dụ: đổi tên sinh viên có id = 05 từ "Nam" thành "Minh").
+ D – Delete: Xóa dữ liệu (ví dụ: xóa sinh viên có ID = 5).

Code
```
<?php

namespace App\Http\Controllers;

use Illuminate\Http\Request;
use App\Models\Product;

class ProductController extends Controller
{
    // READ - Hiển thị danh sách sản phẩm
    public function index()
    {
        $products = Product::all();
        return view('products.index', compact('products'));
    }

    // READ - Hiển thị chi tiết sản phẩm
    public function detail($id)
    {
        $product = Product::findOrFail($id);
        return view('products.detail', compact('product'));
    }

    // CREATE - Hiển thị form thêm sản phẩm
    public function create()
    {
        return view('products.create');
    }

    // CREATE - Lưu sản phẩm mới vào DB
    public function store(Request $request)
    {
        $request->validate([
            'name' => 'required',
            'price' => 'required|numeric',
        ]);

        Product::create($request->all());
        return redirect()->route('products.index')->with('success', 'Thêm sản phẩm thành công!');
    }

    // UPDATE - Hiển thị form sửa sản phẩm
    public function edit($id)
    {
        $product = Product::findOrFail($id);
        return view('products.edit', compact('product'));
    }

    // UPDATE - Cập nhật sản phẩm trong DB
    public function update(Request $request, $id)
    {
        $product = Product::findOrFail($id);
        $product->update($request->all());
        return redirect()->route('products.index')->with('success', 'Cập nhật sản phẩm thành công!');
    }

    // DELETE - Xóa sản phẩm
    public function destroy($id)
    {
        Product::findOrFail($id)->delete();
        return redirect()->route('products.index')->with('success', 'Xóa sản phẩm thành công!');
    }
}
```
# Sprint Meeting 5:
## User Story 11: Middlewere
Đây là một phần rất quan trọng để kiểm soát việc truy cập và bảo vệ route (đặc biệt là phần Authentication, phân quyền admin/user, v.v.).
+ app/Http/Middleware/RedirectIfAuthenticated.php
```
<?php

namespace App\Http\Middleware;

use App\Providers\RouteServiceProvider;
use Closure;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Auth;
use Symfony\Component\HttpFoundation\Response;

class RedirectIfAuthenticated
{
    /**
     * Handle an incoming request.
     *
     * @param  \Closure(\Illuminate\Http\Request): (\Symfony\Component\HttpFoundation\Response)  $next
     */
    public function handle(Request $request, Closure $next, string ...$guards): Response
    {
        $guards = empty($guards) ? [null] : $guards;

        foreach ($guards as $guard) {
            if (Auth::guard($guard)->check()) {
                return redirect(RouteServiceProvider::HOME);
            }
        }

        return $next($request);
    }
}
```
## User Story 12: Authentication
Authentication (xác thực người dùng) trong project
```
<?php

namespace App\Http\Controllers;

use Illuminate\Http\Request;
use Illuminate\Support\Facades\Auth;
use App\Models\User;
use Illuminate\Support\Facades\Hash;

class AuthController extends Controller
{
    // Hiển thị form đăng nhập
    public function showLogin()
    {
        return view('auth.login');
    }

    // Xử lý đăng nhập
    public function login(Request $request)
    {
        $credentials = $request->only('email', 'password');

        if (Auth::attempt($credentials)) {
            $request->session()->regenerate();
            return redirect()->route('home');
        }

        return back()->withErrors([
            'email' => 'Sai email hoặc mật khẩu.',
        ]);
    }

    // Hiển thị form đăng ký
    public function showRegister()
    {
        return view('auth.register');
    }

    // Xử lý đăng ký
    public function register(Request $request)
    {
        $request->validate([
            'name' => 'required|string|max:255',
            'email' => 'required|email|unique:users',
            'password' => 'required|min:6|confirmed',
        ]);

        $user = User::create([
            'name' => $request->name,
            'email' => $request->email,
            'password' => Hash::make($request->password),
        ]);

        Auth::login($user);

        return redirect()->route('home');
    }

    // Đăng xuất
    public function logout(Request $request)
    {
        Auth::logout();
        $request->session()->invalidate();
        $request->session()->regenerateToken();
        return redirect()->route('login');
    }
}
```
Xử lý đăng ký/đăng nhập của wep

## User Story 13: Blade template
1. Cấu trúc Blade Template trong project

<img width="465" height="289" alt="Screenshot 2025-10-16 at 6 06 43 PM" src="https://github.com/user-attachments/assets/3b9f526f-06c7-4a41-bce4-9577ae8a2de6" />

2. File Layout chính – layouts/app.blade.php
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>@yield('title')</title>
    <link href="https://unpkg.com/tailwindcss@^2/dist/tailwind.min.css" rel="stylesheet" />
    <script src="https://cdn.jsdelivr.net/gh/alpinejs/alpine@v2.8.2/dist/alpine.min.js"></script>
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap-icons/font/bootstrap-icons.css">
</head>
<body>
    <div class="flex flex-row">
        <div class="w-64 h-screen bg-blue-800 sticky top-0 text-white">
            <div class="p-4 text-center text-xl font-bold">Admin</div>
            <a href="{{ route('admin/products') }}" class="block p-4 hover:bg-blue-600">
                <i class="bi bi-house-door-fill"></i> Home
            </a>
            <div class="my-4 "></div>
            <a href="{{ route('logout') }}" class="block p-4 hover:bg-blue-600">
                <i class="bi bi-box-arrow-in-right"></i> Logout
            </a>
        </div>
        <div class="flex-1 p-8">
            @yield('contents')
        </div>
    </div>
</body>
</html>
```
3. View kế thừa layout – ví dụ auth/login.blade.php
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta http-equiv="X-UA-Compatible" content="ie=edge">
    <link rel="stylesheet"  href="{{ asset('css/login.css') }}">
    <title>Login</title>
</head>
<body>
    <section>
        <div class="box">
            <h1>Sign In</h1>

            <form action="{{route('login.action')}}" method="post" class="box-log">
                @csrf
                <div class="box-log-lbl">
                    <label for="email">Email</label>
                    <input type="text" name="email" id="email" required="">
                </div>
                
                <div class="box-log-lbl">
                    <label for="password">Password</label>
                    <input type="password" name="password" id="password" required="">
                    @if (session('error'))
                        <span class="error-message">{{ session('error') }}</span>
                    @endif
                </div>

                <div class="box-check">
                    <div class="checkbox">
                        <div>
                            <input type="checkbox" name="remember" id="remember">
                        </div>
                        <div>
                            <label for="remember">Remember me</label>
                        </div>
                    </div>
                    <a href="#">Forget password?</a>
                </div>
                <button>Sign In</button>
                <p>Don't have an account yet? <a href="{{route('register')}}">Sign up</a></p>
            </form>
        </div>
    </section>

   
</body>
</html>
```

Một vài cú pháp Blade quan trọng

<img width="653" height="404" alt="Screenshot 2025-10-16 at 6 09 13 PM" src="https://github.com/user-attachments/assets/50463ca5-3c14-42e0-b890-ec49e2a089e5" />

# Sprint Meeting 7
 
- RESTful API là một kiểu giao tiếp giữa client và server (thường qua HTTP) tuân theo các nguyên tắc REST (Representational State Transfer)
+ Client (frontend, app di động, Postman, v.v.) gửi yêu cầu (request) đến server.
+ Server (Laravel) trả về dữ liệu (response), thường ở dạng JSON.
```
// ============================================================
    // ============== RESTful API (cho SportX app) ================
    // ============================================================

    public function apiIndex()
    {
        return response()->json(Product::orderBy('created_at', 'desc')->get(), 200);
    }

    public function apiShow($id)
    {
        $product = Product::find($id);
        if (!$product) {
            return response()->json(['message' => 'Product not found'], 404);
        }

        return response()->json($product, 200);
    }

    public function apiStore(Request $request)
    {
        $validated = $request->validate([
            'title' => 'required|string|max:255',
            'price' => 'required|numeric|min:0',
            'image_url' => 'nullable|string', // Nếu bạn upload qua API thì dùng URL
        ]);

        $product = Product::create($validated);
        return response()->json($product, 201);
    }

    public function apiUpdate(Request $request, $id)
    {
        $product = Product::find($id);
        if (!$product) {
            return response()->json(['message' => 'Product not found'], 404);
        }

        $product->update($request->only(['title', 'price', 'image_url']));
        return response()->json($product, 200);
    }

    public function apiDestroy($id)
    {
        $product = Product::find($id);
        if (!$product) {
            return response()->json(['message' => 'Product not found'], 404);
        }

        $product->delete();
        return response()->json(['message' => 'Product deleted successfully'], 200);
    }
```
```
Route::get('/products', [ProductController::class, 'apiIndex']);
Route::get('/products/{id}', [ProductController::class, 'apiShow']);
Route::post('/products', [ProductController::class, 'apiStore']);
Route::put('/products/{id}', [ProductController::class, 'apiUpdate']);
Route::delete('/products/{id}', [ProductController::class, 'apiDestroy']);
```

## User Story 14: Restful API (get)

<img width="1675" height="739" alt="Screenshot 2025-10-16 at 6 43 37 PM" src="https://github.com/user-attachments/assets/6ac2f673-a9af-4ba0-8204-e86e852ec3e1" />

## User Story 15: Restful API (Post)
<img width="1232" height="736" alt="Screenshot 2025-10-16 at 7 38 18 PM" src="https://github.com/user-attachments/assets/245dcc0a-1c20-4667-9015-9c7e5289af4e" />

## User Story 16: Restful API (PUT)
<img width="1242" height="824" alt="Screenshot 2025-10-16 at 7 40 41 PM" src="https://github.com/user-attachments/assets/a5718433-8fc2-4b3c-b311-87a56ab93b6e" />

## User Story 17: Restful API (DELETE)
<img width="1246" height="802" alt="Screenshot 2025-10-16 at 7 45 03 PM" src="https://github.com/user-attachments/assets/b786ca0c-52d9-47b5-bbc8-68edeca4da3f" />
