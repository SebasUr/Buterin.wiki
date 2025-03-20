# General
- Use **English** for variable names, functions, and comments.  
- Follow the **DRY (Don't Repeat Yourself)** principle.  
- Use **descriptive names** and avoid unnecessary abbreviations.  

---

## 🐍 Django (Backend API - Python)
### 📁 Project Structure
- Use a **modular structure** with separate apps (`users_app`, `nft_app`, etc.).  
- Example structure:
  ```
  users_app/
  ├── migrations/
  ├── models.py
  ├── views.py
  ├── serializers.py
  ├── urls.py
  ├── tests.py
  └── admin.py
  ```

### Python Code
✔ **Indentation:** 4 spaces (never tabs).  
✔ **Imports:**  
  - First **built-in modules**, then **third-party**, then **local**.  
  - If the imports are of the same type, write them in **descending order** 
  - Use absolute imports and avoid `import *`.  
  ```python
  import os  
  from django.db import models  
  from cart_app.serializers import ShoppingCartSerializer  
  from nft_app.models import Nft
  ```  
✔ **Spacing:**  
  - Leave **one blank line** between functions and classes.  
  - Avoid unnecessary spaces in lists, tuples, and dictionaries.  
  ```python
  # Correct
  data = {"name": "Alice", "age": 25}  
  # Incorrect
  data = { "name" : "Alice" , "age" : 25 }  
  ```  
✔ **Functions and Classes:**  
  - Use `snake_case` for functions and variables.  
  - Use `PascalCase` for classes.  
  ```python
  class Nft(models.Model):
      nft_id = models.AutoField(primary_key=True)
  ```  
✔ **Django Models:** 
  - Use `ForeignKey` or `OneToOneField` for relationships.  
✔ **Django Views (API - DRF)**  
  - Prefer **ViewSets and Serializers** over function-based views.  
  ```python
  from rest_framework import viewsets  
  from .models import Nft  
  from .serializers import NftSerializer  

  class NftViewSet(viewsets.ModelViewSet):  
      queryset = Nft.objects.all()  
      serializer_class = NftSerializer  
  ```

---

## ⚛️ Next.js (Frontend - React & TypeScript)
### 📁 Project Structure
```
frontend/
   ├── public/
   └── src/
       ├── app/
       │   ├── api/
       │   │   ├── api-routes/
       │   │   └── proxy.jsx
       │   ├── cart/
       │   ├── explore/
       │   ├── other-routes/
       │   ├── layout.jsx
       │   └── page.jsx
       ├── components/
       │   ├── layout/
       │   ├── ui/
       │   ├── nft-card.jsx
       │   └── other-component.jsx
       └── lib/
           └── auth.jsx
```

### 📌 JavaScript Code (ESLint + Prettier)
✔ **Indentation:** 2 spaces.  
✔ **Variables:**  
  - Use `const` whenever possible.  
  - Use `let` only if the variable changes.  
  - Avoid `var`.  
  ```js
  const user = "Alice";  
  let balance = 100;  
  ```  
✔ **Functions:**  
  - Use **arrow functions** (`const functionName = () => {}`) instead of `function` when possible.  
  ```js
  const getNFTs = async () => {  
      const response = await fetch("/api/nfts");  
      return response.json();  
  };
  ```  
✔ **React Components:**  
  - Use **PascalCase** for component names.  
  - Avoid unnecessary logic inside `useEffect()`.  
  ```jsx
  const NFTCard = ({ nft }) => {  
      return (  
          <div className="border p-4 rounded-lg">  
              <h2>{nft.name}</h2>  
              <p>Price: {nft.price} ETH</p>  
          </div>  
      );  
  };  
  export default NFTCard;
  ```
✔ **State Management:**  
  - Use **`useState`** for simple states.  
  ```jsx
  const [search, setSearch] = useState("");  
  ```
✔ **Routing in Next.js:**  
  - Use `app/api/` for API handling and remember to use proxy.jsx.  
  - Avoid creating components directly into `app/` (move them to `app/components/`).
✔ **Styling (Tailwind CSS recommended)**  
  - Prefer Tailwind classes over CSS files.  
  - Use `className` instead of inline styles.  
  ```jsx
  <div className="bg-gray-100 p-4 rounded-md shadow-md">  
  ```

---

## 🔗 Backend-Frontend Communication (REST API)
- The frontend consumes the API at `/api/`.  
- Use **ApiProxy or SWR** for HTTP requests.  
  ```js
  const handleLinking = async (event, nft_id) => {  
    event.preventDefault();
    const { response, status } = await ApiProxy.post(
      `http://localhost:8000/api/wishlist/add_item/`,
      { nft_id: nft_id },
      true
    );  
    return response;  
  };
  ```

---

## ✅ Final Best Practices
🔹 Use **.env** files instead of hardcoding credentials.  
🔹 Add comments **only if truly necessary**.  
🔹 **Test your code before pushing**