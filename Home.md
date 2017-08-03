laravel的路由
http方法 
get
post
put
patch
delete
options
<?php
//回调函数的方式
Route::get('/', function () {
    return view('welcome');
});

Route::get('/','[控制器]@[行为]');//控制器一定要带上命名空间

//Route::get('/posts','\App\Http\Controllers\PostController@index');

//Route::post('/posts','\App\Http\Controllers\PostController@index');
/*
 <form action="/posts"  method="POST">
html的表单只支持get和post
</form>

 */


//Route::any('/posts','\App\Http\Controllers\PostController@index');
//路由posts支持所有

//Route::match(['get','post'],'/posts','\App\Http\Controllers\PostController@index');
//只支持get和post或者其他

Route::put('/posts','\App\Http\Controllers\PostController@index');
/*
 <form action="/posts"  method="POST">
   <input type="hidden"  name="_method" value="PUT"/>
    {{method_field("PUT"}}//与前一句等价
</form>

 */
