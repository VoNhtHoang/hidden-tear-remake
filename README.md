         _     _     _     _              _                  
        | |   (_)   | |   | |            | |                 
        | |__  _  __| | __| | ___ _ __   | |_ ___  __ _ _ __ 
        | '_ \| |/ _` |/ _` |/ _ \ '_ \  | __/ _ \/ _` | '__|
        | | | | | (_| | (_| |  __/ | | | | ||  __/ (_| | |   
        |_| |_|_|\__,_|\__,_|\___|_| |_|  \__\___|\__,_|_|   
                                                     
Bản này tôi copy src từ bản gốc: https://github.com/goliate/hidden-tear

**Tính năng**
* Uses AES algorithm to encrypt files.
* Mã hóa khóa AES bằng RSA và gửi về server tùy chỉnh.
* Có thể giao tiếp với c2 caldera.
* Có thể tùy chỉnh thư mục lưu output/ciphertext qua src code.
* Small file size (12 KB)


**Cách dùng**
Compile rồi sử dụng thôi.

* Target file extensions can be change. Default list:

```
var validExtensions = new[]{".txt", ".doc", ".docx", ".xls", ".xlsx", ".ppt", ".pptx", ".odt", ".jpg", ".png", ".csv", ".sql", ".mdb", ".sln", ".php", ".asp", ".aspx", ".html", ".xml", ".psd"};
```
**Legal Warning** 

While this may be helpful for some, there are significant risks. hidden tear may be used only for Educational Purposes. Do not use it as a ransomware! You could go to jail on obstruction of justice charges just for running hidden tear, even though you are innocent.
