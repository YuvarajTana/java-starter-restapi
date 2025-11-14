# Frontend Integration Guide

This guide shows how to consume the REST API from various frontend frameworks.

## Table of Contents
- [Vanilla JavaScript](#vanilla-javascript)
- [React](#react)
- [Vue.js](#vuejs)
- [Angular](#angular)
- [Testing with Postman](#testing-with-postman)

---

## Vanilla JavaScript

### Using Fetch API

```html
<!DOCTYPE html>
<html>
<head>
    <title>User Management</title>
</head>
<body>
    <h1>User Management</h1>

    <div id="users"></div>

    <h2>Add New User</h2>
    <form id="userForm">
        <input type="text" id="name" placeholder="Name" required>
        <input type="email" id="email" placeholder="Email" required>
        <button type="submit">Add User</button>
    </form>

    <script>
        const API_URL = 'http://localhost:8080/api/users';

        // Fetch all users
        async function fetchUsers() {
            try {
                const response = await fetch(API_URL);
                const users = await response.json();
                displayUsers(users);
            } catch (error) {
                console.error('Error fetching users:', error);
            }
        }

        // Display users
        function displayUsers(users) {
            const usersDiv = document.getElementById('users');
            usersDiv.innerHTML = users.map(user => `
                <div>
                    <strong>${user.name}</strong> - ${user.email}
                    <button onclick="deleteUser(${user.id})">Delete</button>
                </div>
            `).join('');
        }

        // Create user
        document.getElementById('userForm').addEventListener('submit', async (e) => {
            e.preventDefault();

            const user = {
                name: document.getElementById('name').value,
                email: document.getElementById('email').value
            };

            try {
                const response = await fetch(API_URL, {
                    method: 'POST',
                    headers: {
                        'Content-Type': 'application/json'
                    },
                    body: JSON.stringify(user)
                });

                if (response.ok) {
                    document.getElementById('userForm').reset();
                    fetchUsers(); // Refresh list
                }
            } catch (error) {
                console.error('Error creating user:', error);
            }
        });

        // Delete user
        async function deleteUser(id) {
            try {
                const response = await fetch(`${API_URL}/${id}`, {
                    method: 'DELETE'
                });

                if (response.ok) {
                    fetchUsers(); // Refresh list
                }
            } catch (error) {
                console.error('Error deleting user:', error);
            }
        }

        // Load users on page load
        fetchUsers();
    </script>
</body>
</html>
```

### Using Axios

```javascript
// First, include Axios: <script src="https://cdn.jsdelivr.net/npm/axios/dist/axios.min.js"></script>

const API_URL = 'http://localhost:8080/api/users';

// GET all users
axios.get(API_URL)
    .then(response => {
        console.log('Users:', response.data);
    })
    .catch(error => {
        console.error('Error:', error);
    });

// POST create user
axios.post(API_URL, {
    name: 'Alice Johnson',
    email: 'alice@example.com'
})
    .then(response => {
        console.log('User created:', response.data);
    })
    .catch(error => {
        console.error('Error:', error);
    });

// PUT update user
axios.put(`${API_URL}/1`, {
    name: 'Updated Name',
    email: 'updated@example.com'
})
    .then(response => {
        console.log('User updated:', response.data);
    })
    .catch(error => {
        console.error('Error:', error);
    });

// DELETE user
axios.delete(`${API_URL}/1`)
    .then(() => {
        console.log('User deleted');
    })
    .catch(error => {
        console.error('Error:', error);
    });
```

---

## React

### Create a User Management Component

```jsx
import React, { useState, useEffect } from 'react';

const API_URL = 'http://localhost:8080/api/users';

function UserManagement() {
    const [users, setUsers] = useState([]);
    const [formData, setFormData] = useState({ name: '', email: '' });

    // Fetch users on component mount
    useEffect(() => {
        fetchUsers();
    }, []);

    const fetchUsers = async () => {
        try {
            const response = await fetch(API_URL);
            const data = await response.json();
            setUsers(data);
        } catch (error) {
            console.error('Error fetching users:', error);
        }
    };

    const handleSubmit = async (e) => {
        e.preventDefault();

        try {
            const response = await fetch(API_URL, {
                method: 'POST',
                headers: {
                    'Content-Type': 'application/json',
                },
                body: JSON.stringify(formData),
            });

            if (response.ok) {
                setFormData({ name: '', email: '' });
                fetchUsers(); // Refresh the list
            }
        } catch (error) {
            console.error('Error creating user:', error);
        }
    };

    const deleteUser = async (id) => {
        try {
            const response = await fetch(`${API_URL}/${id}`, {
                method: 'DELETE',
            });

            if (response.ok) {
                fetchUsers(); // Refresh the list
            }
        } catch (error) {
            console.error('Error deleting user:', error);
        }
    };

    return (
        <div>
            <h1>User Management</h1>

            <div>
                <h2>Users</h2>
                {users.map(user => (
                    <div key={user.id}>
                        <strong>{user.name}</strong> - {user.email}
                        <button onClick={() => deleteUser(user.id)}>Delete</button>
                    </div>
                ))}
            </div>

            <div>
                <h2>Add New User</h2>
                <form onSubmit={handleSubmit}>
                    <input
                        type="text"
                        placeholder="Name"
                        value={formData.name}
                        onChange={(e) => setFormData({ ...formData, name: e.target.value })}
                        required
                    />
                    <input
                        type="email"
                        placeholder="Email"
                        value={formData.email}
                        onChange={(e) => setFormData({ ...formData, email: e.target.value })}
                        required
                    />
                    <button type="submit">Add User</button>
                </form>
            </div>
        </div>
    );
}

export default UserManagement;
```

### Using React Query (Recommended for Production)

```jsx
import { useQuery, useMutation, useQueryClient } from '@tanstack/react-query';

const API_URL = 'http://localhost:8080/api/users';

function UserManagement() {
    const queryClient = useQueryClient();

    // Fetch users
    const { data: users, isLoading } = useQuery({
        queryKey: ['users'],
        queryFn: async () => {
            const response = await fetch(API_URL);
            return response.json();
        }
    });

    // Create user mutation
    const createMutation = useMutation({
        mutationFn: (newUser) => {
            return fetch(API_URL, {
                method: 'POST',
                headers: { 'Content-Type': 'application/json' },
                body: JSON.stringify(newUser),
            });
        },
        onSuccess: () => {
            queryClient.invalidateQueries(['users']);
        }
    });

    // Delete user mutation
    const deleteMutation = useMutation({
        mutationFn: (id) => {
            return fetch(`${API_URL}/${id}`, { method: 'DELETE' });
        },
        onSuccess: () => {
            queryClient.invalidateQueries(['users']);
        }
    });

    if (isLoading) return <div>Loading...</div>;

    return (
        <div>
            {/* Component UI */}
        </div>
    );
}
```

---

## Vue.js

### Using Composition API

```vue
<template>
  <div>
    <h1>User Management</h1>

    <div>
      <h2>Users</h2>
      <div v-for="user in users" :key="user.id">
        <strong>{{ user.name }}</strong> - {{ user.email }}
        <button @click="deleteUser(user.id)">Delete</button>
      </div>
    </div>

    <div>
      <h2>Add New User</h2>
      <form @submit.prevent="createUser">
        <input v-model="formData.name" type="text" placeholder="Name" required>
        <input v-model="formData.email" type="email" placeholder="Email" required>
        <button type="submit">Add User</button>
      </form>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue';

const API_URL = 'http://localhost:8080/api/users';
const users = ref([]);
const formData = ref({ name: '', email: '' });

const fetchUsers = async () => {
  try {
    const response = await fetch(API_URL);
    users.value = await response.json();
  } catch (error) {
    console.error('Error fetching users:', error);
  }
};

const createUser = async () => {
  try {
    const response = await fetch(API_URL, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(formData.value),
    });

    if (response.ok) {
      formData.value = { name: '', email: '' };
      await fetchUsers();
    }
  } catch (error) {
    console.error('Error creating user:', error);
  }
};

const deleteUser = async (id) => {
  try {
    const response = await fetch(`${API_URL}/${id}`, {
      method: 'DELETE',
    });

    if (response.ok) {
      await fetchUsers();
    }
  } catch (error) {
    console.error('Error deleting user:', error);
  }
};

onMounted(() => {
  fetchUsers();
});
</script>
```

---

## Angular

### Create a User Service

```typescript
// user.service.ts
import { Injectable } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { Observable } from 'rxjs';

export interface User {
  id?: number;
  name: string;
  email: string;
}

@Injectable({
  providedIn: 'root'
})
export class UserService {
  private apiUrl = 'http://localhost:8080/api/users';

  constructor(private http: HttpClient) {}

  getUsers(): Observable<User[]> {
    return this.http.get<User[]>(this.apiUrl);
  }

  getUser(id: number): Observable<User> {
    return this.http.get<User>(`${this.apiUrl}/${id}`);
  }

  createUser(user: User): Observable<User> {
    return this.http.post<User>(this.apiUrl, user);
  }

  updateUser(id: number, user: User): Observable<User> {
    return this.http.put<User>(`${this.apiUrl}/${id}`, user);
  }

  deleteUser(id: number): Observable<void> {
    return this.http.delete<void>(`${this.apiUrl}/${id}`);
  }
}
```

### Create a Component

```typescript
// user-list.component.ts
import { Component, OnInit } from '@angular/core';
import { UserService, User } from './user.service';

@Component({
  selector: 'app-user-list',
  template: `
    <div>
      <h1>User Management</h1>

      <div *ngFor="let user of users">
        <strong>{{ user.name }}</strong> - {{ user.email }}
        <button (click)="deleteUser(user.id!)">Delete</button>
      </div>

      <h2>Add New User</h2>
      <form (ngSubmit)="createUser()">
        <input [(ngModel)]="newUser.name" name="name" placeholder="Name" required>
        <input [(ngModel)]="newUser.email" name="email" type="email" placeholder="Email" required>
        <button type="submit">Add User</button>
      </form>
    </div>
  `
})
export class UserListComponent implements OnInit {
  users: User[] = [];
  newUser: User = { name: '', email: '' };

  constructor(private userService: UserService) {}

  ngOnInit() {
    this.loadUsers();
  }

  loadUsers() {
    this.userService.getUsers().subscribe(
      users => this.users = users,
      error => console.error('Error loading users:', error)
    );
  }

  createUser() {
    this.userService.createUser(this.newUser).subscribe(
      () => {
        this.newUser = { name: '', email: '' };
        this.loadUsers();
      },
      error => console.error('Error creating user:', error)
    );
  }

  deleteUser(id: number) {
    this.userService.deleteUser(id).subscribe(
      () => this.loadUsers(),
      error => console.error('Error deleting user:', error)
    );
  }
}
```

---

## Testing with Postman

1. **Import Collection**: Create a new collection called "Java REST API"

2. **GET All Users**
   - Method: GET
   - URL: `http://localhost:8080/api/users`

3. **GET User by ID**
   - Method: GET
   - URL: `http://localhost:8080/api/users/1`

4. **POST Create User**
   - Method: POST
   - URL: `http://localhost:8080/api/users`
   - Headers: `Content-Type: application/json`
   - Body (raw JSON):
     ```json
     {
       "name": "Alice Johnson",
       "email": "alice@example.com"
     }
     ```

5. **PUT Update User**
   - Method: PUT
   - URL: `http://localhost:8080/api/users/1`
   - Headers: `Content-Type: application/json`
   - Body (raw JSON):
     ```json
     {
       "name": "John Updated",
       "email": "john.updated@example.com"
     }
     ```

6. **DELETE User**
   - Method: DELETE
   - URL: `http://localhost:8080/api/users/1`

---

## Common Issues and Solutions

### CORS Errors
If you encounter CORS errors, the API already has `@CrossOrigin(origins = "*")` configured. For production, replace `"*"` with your frontend domain.

### Network Errors
Make sure:
1. The Java API is running on `http://localhost:8080`
2. Your frontend is not blocking the request
3. Check browser console for detailed error messages

### Validation Errors
The API validates:
- Name: 2-50 characters, required
- Email: Valid email format, required

Example error response:
```json
{
  "timestamp": "2024-01-01T10:00:00.000+00:00",
  "status": 400,
  "error": "Bad Request",
  "message": "Validation failed"
}
```
