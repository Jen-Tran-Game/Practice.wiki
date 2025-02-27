
```
for (const auto& account : outData)
```

* **`outData`**: là một mảng JSON
* **`account`**: đại diện cho từng **đối tượng JSON** (một phần tử trong mảng `outData`).

> Nếu `name` nhập vào giống với `inputName` thì in ra màn hình thông tin của người đó

```
if (account["name"].get<string>() == inputName)
        {
            cout << "User found !" << endl; 
            cout << "Name: " << account["name"] << endl; 
            cout << "Age: " << account["age"] << endl; 
            cout << "Height: " << account["height"] << endl;
            cout << "School: " << account["school"] << endl;
            cout << "Username: " << account["username"] << endl; 
            cout << "Password: " << account["password"] << endl; 
            return 0;
        }
```

`return 0`: nếu dùng thì sẽ thoát khỏi chương trình, khác với `break` . `break` chỉ thoát khỏi đoạn lệnh đang chạy, ví dụ thoát khỏi vòng lặp `for`, `while`, `do while`.
