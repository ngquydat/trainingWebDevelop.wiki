https://github.com/ngquydat/trainingWebDevelop/pull/3

Create a personal blog app (laravel)

- [ ] 1. [Cài đặt Composer](https://getcomposer.org/) (tool quản lý các plugin php)
- [ ] 2. Cài đặt laravel installer
- [ ] 3. Tạo project Blog
- [ ] 4. Chạy thử project
- [ ] 5. Tạo Database cho Blog
- [ ] 6. Config database vừa tạo cho project Blog
- [ ] 7. create a posts table and install it in the database
- [ ] 8. Generate App key
- [ ] 9. Add some users
- [ ] 10. Tích hợp module Authenticate (login và register)
- [ ] 11. Thêm Router (điều hướng các url request)
- [ ] 12. Create model
- [ ] 13. Create Views
- [ ] 14. Create Controller
- [ ] 15. Paginating the content
- [ ] 16. Run app

# 1. [Cài đặt Composer](https://getcomposer.org/) (tool quản lý các plugin php)
cài xong, mở git bash gõ lệnh ```composer --v``` để check xem đã sử dụng dc chưa
xem thêm [composer là gì?](https://freetuts.net/composer-la-gi-695.html)
# 2. Cài đặt laravel installer
mở git bash gõ lệnh: 
```
$ composer global require "laravel/installer"
$ laravel --version
```
# 3. Tạo project Blog
```
$ cd /c/xampp/htdocs
$ laravel new Blog
```
# 4. Chạy thử project
```
$ cd /c/xampp/htdocs/Blog
$ php artisan serve
```
mở trình duyệt và gõ: http://localhost:8000/
muốn tắt server đi thì quay trở lại git bash và nhấn tổ hợp phím Ctrl + C

# 5. Tạo Database cho Blog
+ Mở **Xampp Control Panel** -> Start MySQL -> click Shell để mở cửa sổ lệnh của mysql
+ Login vào mysql: gõ ```mysql -u root```
+ Tạo database: gõ ```create database laravel_blog```
gõ ```show database``` sẽ thấy database vừa tạo
# 6. Config database vừa tạo cho project Blog
+ mở git bash, gõ:
```
$ cd /c/xampp/htdocs/Blog
$ vim .env
```
nhấn ```i``` để chuyển sang chế độ edit.
tìm tới dòng ```mysql``` và sửa lại như bên dưới
```php
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=laravel_blog
DB_USERNAME=root
DB_PASSWORD=
```
nhấn ```:wq``` để save và close file.
+ sửa file AppServiceProvider.php
```
$ vim /c/xampp/htdocs/trainingWebDevelop/Blog/app/Providers/AppServiceProvider.php 
```
nhấn i để chuyển sang chế độ edit và sửa như bên dưới
```php
use Illuminate\Support\ServiceProvider;
use Illuminate\Support\Facades\Schema;

class AppServiceProvider extends ServiceProvider
{
      public function boot()
      {
            Schema::defaultStringLength(191);
      }
...
}
```
nhấn ```:wq``` để save và close file.
+ chạy lệnh bên dưới để biết đã connect dc db chưa và khởi tạo 3 bảng mặc định của laravel (migrations, password_resets, users)
```php artisan migrate```
+ xác nhận trong mysql là 3 bảng trên đã dc tạo 
mở mysql shell ở XAMPP CONTROL PANEL và gõ
```
$ mysql -u root
$ show databases;
$ use laravel_blog;
$ show tables;
```
sẽ thấy 3 bảng mặc định của laravel đã dc tạo 
# 7. create a posts table and install it in the database
mở git bash gõ: 
```
$ cd /c/xampp/htdocs/trainingWebDevelop/Blog/
$ php artisan make:migration create_posts_table --table=posts --create
$ cd database/migrations
$ vim xxx_create_posts_table.php
```
+ sửa lại hàm up() và down() như bên dưới
```php
public function up()
{
    Schema::create('posts', function(Blueprint $table)
    {
        $table->increments('id');
        $table->string('title');
        $table->text('content');
        $table->integer('author_id');
        $table->timestamps();
    });
}

public function down()
{
    Schema::drop('posts');
}
```
+ chạy lệnh artisan bên dưới để install vào database
```
$ cd /c/xampp/htdocs/trainingWebDevelop/Blog/
$ php artisan migrate
```
vào mysql để xác nhận xem bảng posts đã dc tạo chưa bằng lệnh ```show tables``` như ở trên kia.
# 8. Generate App key
```php artisan key:generate``` :lệnh này sẽ tạo 1 key mới cho app trong file ```.env:APP_KEY```
# 9. Add some users
+ tạo migration file
```php artisan make:migration add_some_users``` : lệnh này sẽ tạo 1 file mới trong ```database/migrations```
+ sửa hàm up() trong file vừa tạo
```php
use App\User;
...
public function up()
{
    User::create(
        array
        (
            'email'    => 'your@email.com',
            'password' => Hash::make('password'),
            'name'     => 'John Doe'
        )
    );
}
```
+ chạy lệnh: ```php artisan migrate```
# 10. Tích hợp module Authenticate (login và register)
+ chỉ cần chạy lệnh bên dưới:
```
$ php artisan make:auth
```
+ lệnh trên sẽ sinh ra các file và folder như bên dưới
```
app/Http/Controllers/HomeController.php
resources/views/auth/
resources/views/home.blade.php
resources/views/layouts/
```
và nó cũng thêm 2 dòng bên dưới vào file `routes/web.php` 
```php
Auth::routes();
Route::get('/home', 'HomeController@index')->name('home');
```
+ thử access vào http://localhost:8000/ 
lúc này sẽ xuất hiện thêm 2 button: `LOGIN` và `REGISTER`
click vào `REGISTER` để đăng ký 1 user sau đó `LOGIN` thử xem thế nào
# 11. Thêm Router (điều hướng các url request)
Mở file routes/web.php và sửa lại như bên dưới
```php
Route::get('/', function () {
    return view('welcome');
});

Auth::routes();

Route::get('/home', 'HomeController@index')->name('home');
Route::get('/admin'     , array('as' => 'admin_area'    , 'uses' => 'PostController@getAdmin'));
Route::post('/add'      , array('as' => 'add_new_post'  , 'uses' => 'PostController@postAdd'));
```
# 12. Create model
+ Tạo file `Post.php` trong folder `app` với nội dung bên dưới:
```php
<?php
namespace App;

use Illuminate\Database\Eloquent\Model;

class Post extends Model
{
    protected $table = 'posts';

    protected $fillable = array('title','content','author_id');

    public $timestamps = true;

    public function Author()
    {
          return $this->belongsTo('App\User','author_id');
    }
}
```
# 13. Create Views
+ Sửa lại file  `home.blade.php` trong folder `resources/views` với nội dung bên dưới
```php
@extends('layouts.app')

@section('content')
<div class="container">
    <div class="row justify-content-center">
        <div class="col-md-8">
            <div class="card">
                <div class="card-header">Dashboard</div>

                <div class="card-body">
                    @if (session('status'))
                        <div class="alert alert-success" role="alert">
                            {{ session('status') }}
                        </div>
                    @endif

                    You are logged in!<a class="btn btn-primary" href="{{URL('/admin')}}">{{ __('Thêm bình luận') }}</a>
                </div>
                <div style="padding: 10px">
                    <section id="main">
                        <section id="content">
                        @foreach($posts as $post)
                            <article>
                                <h2>{{$post->title}}</h2>
                                <p>{{$post->content}}</p>
                                <p><small>Posted by <b>{{$post->Author->name}}</b> at <b>{{$post->created_at}}</b></small></p>
                                <hr>
                            </article>
                        @endforeach
                        </section>
                    </section>
                </div>
            </div>
        </div>
    </div>
</div>
@endsection
```
+ Tạo file `addpost.blade.php` trong folder `resources/views` với nội dung bên dưới
```php
<html>
<head>
    <link href="{{ asset('css/app.css') }}" rel="stylesheet">
</head>
<body>
<section class="container">
    <div class="row justify-content-center">
        <div class="col-md-8">
            <div class="card">
                <div class="card-header">Thêm bình luận</div>
                <div class="card-body">
                    <form method="POST" action="{{URL('add')}}">
                        @csrf
                        <div class="form-group row">
                            <label for="email" class="col-md-4 col-form-label text-md-right">Post Title</label>
                            <div class="col-md-6"><input type="text" name="title" value="" required="required" autofocus="autofocus" class="form-control"></div>
                        </div>
                        <div class="form-group row">
                            <label for="password" class="col-md-4 col-form-label text-md-right">Post Content</label>
                            <div class="col-md-6"><textarea name="content" required="required" class="form-control"></textarea></div>
                        </div>
                        <div class="form-group row mb-0">
                            <div class="col-md-8 offset-md-4"><button type="submit" class="btn btn-primary">Gửi</button></div>
                        </div>
                    </form>
                </div>
            </div>
        </div>
    </div>
</section>
</body>
</html>
```
# 14. Create Controller
+ edit file `HomeController.php` trong folder `app/Http/Controllers` với nội dung bên dưới
```php
<?php

namespace App\Http\Controllers;

use Illuminate\Http\Request;
use View;
use App\Post;

class HomeController extends Controller
{
    /**
     * Create a new controller instance.
     *
     * @return void
     */
    public function __construct()
    {
        $this->middleware('auth');
    }

    /**
     * Show the application dashboard.
     *
     * @return \Illuminate\Contracts\Support\Renderable
     */
    public function index()
    {
        $posts = Post::with('Author')->orderBy('id', 'DESC')->get();
        return View::make('home')->with('posts',$posts);
    }
}
```
+ Tạo file `PostController.php` trong folder `app/Http/Controllers` với nội dung bên dưới
```php
<?php
namespace App\Http\Controllers;

use Auth;
use View;
use App\Post;
use Illuminate\Support\Facades\Input;

class PostsController extends Controller
{
    /**
     * Create a new controller instance.
     *
     * @return void
     */
    public function __construct()
    {
        $this->middleware('auth');
    }
    public function index()
    {
        $posts = Post::with('Author')->orderBy('id', 'DESC')->get();
        return View::make('home')->with('posts',$posts);
    }
    public function getAdmin()
    {
        return View::make('addpost');
    }
    public function postAdd()
    {
        Post::create(array(
            'title'     => Input::get('title'),
            'content'   => Input::get('content'),
            'author_id' => Auth::user()->id
        ));
        return redirect('/home');
    }
}
```
# 15. Paginating the content
+ Sửa lại hàm index trong HomeController
```php
$posts = Post::with('Author')->orderBy('id', 'DESC')->paginate(5);
```
+ Sửa lại views `home.blade.php`: thêm `{{$posts->links()}}` vào dưới cùng của `<section id="main">` như bên dưới
```php
<section id="main">
    <section id="content">
    @foreach($posts as $post)
        <article>
            <h2>{{$post->title}}</h2>
            <p>{{$post->content}}</p>
            <p><small>Posted by <b>{{$post->Author->name}}</b> at <b>{{$post->created_at}}</b></small></p>
            <hr>
        </article>
    @endforeach
    </section>
    {{$posts->links()}}
</section>
```
# 16. Run app
`php artisan serve` then goto http://localhost:8000
