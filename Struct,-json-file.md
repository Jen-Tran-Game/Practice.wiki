
<<<<<<< HEAD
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
            break;
        }
```
=======
>>>>>>> aa28296eb107ad0b8c42ce277bcd0fb1e78630d9
