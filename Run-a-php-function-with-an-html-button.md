## چطور میتونم یک فانکشن php را با دکمه html اجرا کنم
برای اجرای یک فانکشن PHP با استفاده از یک دکمه HTML، می‌توانید از تکنیک AJAX استفاده کنید. ابتدا یک فانکشن PHP ایجاد کنید و سپس از یک کد HTML و JavaScript به صورت زیر استفاده کنید:

    PHP Function:

    ابتدا یک فایل PHP به نام function.php ایجاد کنید و در آن یک فانکشن ساده تعریف کنید که مثلاً یک متن را چاپ کند.
`<?php
 
    echo "Hello, World!";

    $path = "E:\htdocs\img\images";
    exec("EXPLORER /E,$path");
?>`
### HTML Button:

سپس یک فایل HTML به نام index.html ایجاد کرده و یک دکمه با id خاص برای اجرای فانکشن PHP در این فایل قرار دهید.
`<!DOCTYPE html>
<html>
<head>
    <title>Run PHP Function</title>
    <script src="https://code.jquery.com/jquery-3.6.0.min.js"></script>
</head>
<body>
    <button id="runFunction">Run PHP Function</button>
    <div id="result"></div>
</body>
</html>`
### JavaScript (AJAX):
در انتهای فایل HTML، این قطعه کد JavaScript را بنویسید تا زمانی که دکمه کلیک شود، تابع PHP اجرا شود.
`<script>
$(document).ready(function(){
    $('#runFunction').click(function(){
        $.ajax({
            url: 'function.php',
            type: 'POST',
            success: function(response){
                $('#result').html(response);
            }
        });
    });
});
</script>`
پس از اجرای این فایل HTML، زمانی که بر روی دکمه کلیک کنید، فانکشن PHP اجرا می‌شود و نتیجه آن در صفحه HTML نمایش داده می‌شود.
