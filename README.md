# Praktikum API Laravel - Modul 7

**Mata Kuliah:** Pemrograman Berorientasi Platform  
**Topik:** API pada Framework Laravel  
**Tujuan:** Memahami dan mengimplementasikan RESTful API dengan operasi CRUD, relasi kategori, serta otentikasi menggunakan Laravel Sanctum.

---

## Prasyarat

Pastikan sudah terinstall:
- PHP >= 8.2
- Composer
- MySQL (XAMPP/Laragon atau server lokal)
- Postman (untuk testing API)

---

## Langkah 1: Membuat Project Laravel

1. Buka terminal/CMD.
2. Arahkan ke folder tempat project akan dibuat.
3. Jalankan perintah (pastikan folder dalam keadaan kosong):

```bash
composer create-project laravel/laravel .
```

> **Catatan:** Tanda titik (`.`) berarti menginstall Laravel **langsung di folder saat ini** (tidak membuat subfolder baru).

---

## Langkah 2: Konfigurasi Database

1. Buat database MySQL, misal: `db_api_praktikum`
2. Edit file `.env` di root project:

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=db_api_praktikum
DB_USERNAME=root
DB_PASSWORD=
```

3. Jalankan migrasi default (tabel users, jobs, dll):

```bash
php artisan migrate
```

---

## Langkah 3: Membuat Migration dan Model (dengan relasi kategori)

### 3.1. Model dan Migration Category

```bash
php artisan make:model Category -m
```

Edit migration `database/migrations/..._create_categories_table.php`:

```php
public function up()
{
    Schema::create('categories', function (Blueprint $table) {
        $table->id();
        $table->string('name')->unique();
        $table->timestamps();
    });
}
```

### 3.2. Model dan Migration Post (dengan foreign key `category_id`)

```bash
php artisan make:model Post -m
```

Edit migration `database/migrations/..._create_posts_table.php`:

```php
public function up()
{
    Schema::create('posts', function (Blueprint $table) {
        $table->id();
        $table->string('title');
        $table->text('content');
        $table->foreignId('category_id')->constrained()->onDelete('cascade');
        $table->timestamps();
    });
}
```

### 3.3. Jalankan migrasi

```bash
php artisan migrate
```

### 3.4. Tambahkan relasi di model

**app/Models/Category.php**:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;

class Category extends Model
{
    use HasFactory;
    protected $fillable = ['name'];

    public function posts()
    {
        return $this->hasMany(Post::class);
    }
}
```

**app/Models/Post.php**:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;

class Post extends Model
{
    use HasFactory;
    protected $fillable = ['title', 'content', 'category_id'];

    public function category()
    {
        return $this->belongsTo(Category::class);
    }
}
```

---

## Langkah 4: Membuat Controller API untuk Post

```bash
php artisan make:controller Api/PostController --api
```

Isi `app/Http/Controllers/Api/PostController.php` dengan kode berikut (semua response JSON):

```php
<?php

namespace App\Http\Controllers\Api;

use App\Http\Controllers\Controller;
use App\Models\Post;
use Illuminate\Http\Request;

class PostController extends Controller
{
    public function index()
    {
        $posts = Post::with('category')->get();
        return response()->json([
            'success' => true,
            'data'    => $posts
        ], 200);
    }

    public function store(Request $request)
    {
        $validated = $request->validate([
            'title'       => 'required|string|max:255',
            'content'     => 'required|string',
            'category_id' => 'required|exists:categories,id'
        ]);

        $post = Post::create($validated);
        $post->load('category');

        return response()->json([
            'success' => true,
            'data'    => $post
        ], 201);
    }

    public function show($id)
    {
        $post = Post::with('category')->find($id);
        if (!$post) {
            return response()->json([
                'success' => false,
                'message' => 'Post not found'
            ], 404);
        }
        return response()->json([
            'success' => true,
            'data'    => $post
        ], 200);
    }

    public function update(Request $request, $id)
    {
        $post = Post::find($id);
        if (!$post) {
            return response()->json([
                'success' => false,
                'message' => 'Post not found'
            ], 404);
        }

        $validated = $request->validate([
            'title'       => 'sometimes|string|max:255',
            'content'     => 'sometimes|string',
            'category_id' => 'sometimes|exists:categories,id'
        ]);

        $post->update($validated);
        $post->load('category');

        return response()->json([
            'success' => true,
            'data'    => $post
        ], 200);
    }

    public function destroy($id)
    {
        $post = Post::find($id);
        if (!$post) {
            return response()->json([
                'success' => false,
                'message' => 'Post not found'
            ], 404);
        }

        $post->delete();
        return response()->json([
            'success' => true,
            'message' => 'Post deleted successfully'
        ], 200);
    }
}
```

---

## Langkah 5: Menguji API Tanpa Otentikasi (via Postman)

### 5.1. Seeder untuk kategori (supaya ada data)

```bash
php artisan make:seeder CategorySeeder
```

Isi `database/seeders/CategorySeeder.php`:

```php
<?php

namespace Database\Seeders;

use Illuminate\Database\Seeder;
use App\Models\Category;

class CategorySeeder extends Seeder
{
    public function run()
    {
        Category::create(['name' => 'Teknologi']);
        Category::create(['name' => 'Lifestyle']);
        Category::create(['name' => 'Pendidikan']);
    }
}
```

Jalankan seeder:

```bash
php artisan db:seed --class=CategorySeeder
```

### 5.2. Jalankan server Laravel

```bash
php artisan serve
```

Server berjalan di `http://127.0.0.1:8000`.

### 5.3. Testing dengan Postman (tanpa auth)

**GET** `http://127.0.0.1:8000/api/posts`
- Headers: `Accept: application/json`
- Response: JSON array posts + kategori

**POST** `http://127.0.0.1:8000/api/posts`
- Headers: `Accept: application/json`, `Content-Type: application/json`
- Body (raw JSON):
```json
{
    "title": "Postingan Pertama",
    "content": "Ini konten postingan",
    "category_id": 1
}
```
- Response: JSON data post + kategori

**GET** `http://127.0.0.1:8000/api/posts/1` (detail)

**PUT** `http://127.0.0.1:8000/api/posts/1`
- Body: `{"title": "Judul Diupdate"}`

**DELETE** `http://127.0.0.1:8000/api/posts/1`

---

## Langkah 6: Otentikasi dengan Laravel Sanctum

### 6.1. Install Sanctum

```bash
composer require laravel/sanctum
php artisan vendor:publish --provider="Laravel\Sanctum\SanctumServiceProvider"
php artisan migrate
```

### 6.2. Konfigurasi middleware Sanctum (Laravel 11)

Edit `bootstrap/app.php` dan tambahkan di bagian `->withMiddleware`:

```php
->withMiddleware(function (Middleware $middleware) {
    $middleware->api(prepend: [
        \Laravel\Sanctum\Http\Middleware\EnsureFrontendRequestsAreStateful::class,
    ]);
})
```

### 6.3. Tambahkan trait `HasApiTokens` ke model User

**app/Models/User.php**:

```php
use Laravel\Sanctum\HasApiTokens; // tambahkan di awal

class User extends Authenticatable
{
    use HasApiTokens, HasFactory, Notifiable;
    // ...
}
```

### 6.4. Buat AuthController

```bash
php artisan make:controller Api/AuthController
```

Isi `app/Http/Controllers/Api/AuthController.php`:

```php
<?php

namespace App\Http\Controllers\Api;

use App\Http\Controllers\Controller;
use App\Models\User;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Hash;
use Illuminate\Validation\ValidationException;

class AuthController extends Controller
{
    public function register(Request $request)
    {
        $request->validate([
            'name'     => 'required|string|max:255',
            'email'    => 'required|string|email|max:255|unique:users',
            'password' => 'required|string|min:8',
        ]);

        $user = User::create([
            'name'     => $request->name,
            'email'    => $request->email,
            'password' => Hash::make($request->password),
        ]);

        $token = $user->createToken('auth_token')->plainTextToken;

        return response()->json([
            'success'      => true,
            'access_token' => $token,
            'token_type'   => 'Bearer',
        ], 201);
    }

    public function login(Request $request)
    {
        $request->validate([
            'email'    => 'required|email',
            'password' => 'required',
        ]);

        $user = User::where('email', $request->email)->first();

        if (!$user || !Hash::check($request->password, $user->password)) {
            throw ValidationException::withMessages([
                'email' => ['The provided credentials are incorrect.'],
            ]);
        }

        $token = $user->createToken('auth_token')->plainTextToken;

        return response()->json([
            'success'      => true,
            'access_token' => $token,
            'token_type'   => 'Bearer',
        ]);
    }

    public function logout(Request $request)
    {
        $request->user()->currentAccessToken()->delete();

        return response()->json([
            'success' => true,
            'message' => 'Logged out successfully'
        ]);
    }
}
```

### 6.5. Update route `routes/api.php`

```php
<?php

use App\Http\Controllers\Api\AuthController;
use App\Http\Controllers\Api\PostController;
use Illuminate\Support\Facades\Route;

// Route publik
Route::post('/register', [AuthController::class, 'register']);
Route::post('/login', [AuthController::class, 'login']);

// Route terproteksi
Route::middleware('auth:sanctum')->group(function () {
    Route::apiResource('posts', PostController::class);
    Route::post('/logout', [AuthController::class, 'logout']);
});
```

### 6.6. Bersihkan cache dan restart server

```bash
php artisan optimize:clear
php artisan serve
```

---

## Langkah 7: Menguji API dengan Otentikasi di Postman

### 7.1. Registrasi user

- **Method:** POST
- **URL:** `http://127.0.0.1:8000/api/register`
- **Headers:** `Accept: application/json`, `Content-Type: application/json`
- **Body (raw JSON):**
```json
{
    "name": "Mahasiswa Contoh",
    "email": "mahasiswa@example.com",
    "password": "password123"
}
```
- **Response:** Berisi `access_token` (simpan token ini).

### 7.2. Login (jika sudah punya user)

- **Method:** POST
- **URL:** `http://127.0.0.1:8000/api/login`
- **Body:** `{"email": "mahasiswa@example.com", "password": "password123"}`
- **Response:** Token baru.

### 7.3. Mengakses endpoint posts (wajib token)

- **Method:** GET
- **URL:** `http://127.0.0.1:8000/api/posts`
- **Headers:**
  - `Accept: application/json`
  - `Authorization: Bearer <access_token>`

**Jika token tidak disertakan atau salah, response `401 Unauthorized` (JSON).**

### 7.4. Membuat post baru (dengan token)

- **Method:** POST
- **URL:** `http://127.0.0.1:8000/api/posts`
- **Headers:** `Accept: application/json`, `Content-Type: application/json`, `Authorization: Bearer <token>`
- **Body:**
```json
{
    "title": "Postingan Terautentikasi",
    "content": "Hanya user login yang bisa membuat post",
    "category_id": 1
}
```

### 7.5. Logout (menghapus token)

- **Method:** POST
- **URL:** `http://127.0.0.1:8000/api/logout`
- **Header:** `Authorization: Bearer <token>`
- **Response:** `{"success": true, "message": "Logged out successfully"}`

---

## Kesimpulan

- Seluruh response API dalam format JSON (tidak ada view/blade).
- Relasi antara `Post` dan `Category` telah diterapkan.
- Operasi CRUD berfungsi dengan baik.
- API diamankan menggunakan token dari Laravel Sanctum.
- Praktikum siap dijalankan oleh mahasiswa dengan mengikuti langkah-langkah di atas.