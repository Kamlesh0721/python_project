# Django Todo API - 5 Different Implementation Approaches

This repository demonstrates **5 different ways** to implement the same Todo API using Django REST Framework. Each approach showcases different patterns and techniques for building REST APIs, from the most automated to the most manual implementations.

## 🚀 Quick Start

Each project can be run independently on different ports:

```bash
# Todo 1 - ViewSets with Router (Port 8000)
cd todo
python manage.py runserver 8000

# Todo 2 - Generic Views (Port 8001)
cd todo_2
python manage.py runserver 8001

# Todo 3 - Mixins with Generic Views (Port 8002)
cd todo_3
python manage.py runserver 8003

# Todo 4 - Class-Based APIView (Port 8003)
cd todo_4
python manage.py runserver 8001

# Todo 5 - Function-Based Views (Port 8004)
cd todo_5
python manage.py runserver 8002
```

## 📋 API Endpoints

All implementations provide the same REST API endpoints:

- `GET /api/todos/` - List all todos
- `POST /api/todos/` - Create a new todo
- `GET /api/todos/{id}/` - Retrieve a specific todo
- `PUT /api/todos/{id}/` - Update a specific todo
- `DELETE /api/todos/{id}/` - Delete a specific todo

## 🏗️ Implementation Approaches

### 1. **ViewSets with Router** (`todo/`)
**Most Automated Approach**

```python
# views.py
from rest_framework import viewsets

class TodoViewSet(viewsets.ModelViewSet):
    queryset = Todo.objects.all().order_by('id')
    serializer_class = TodoSerializer

# urls.py
from rest_framework.routers import DefaultRouter

router = DefaultRouter()
router.register(r'todos', TodoViewSet, basename='todo')
urlpatterns = router.urls
```

**Pros:**
- Minimal code required
- Automatic URL routing
- Built-in CRUD operations
- Consistent REST patterns

**Cons:**
- Less control over individual operations
- Harder to customize specific behaviors

---

### 2. **Generic Views** (`todo_2/`)
**High-Level Class-Based Views**

```python
# views.py
from rest_framework import generics

class TodoListCreate(generics.ListCreateAPIView):
    queryset = Todo.objects.all()
    serializer_class = TodoSerializer

class TodoDetail(generics.RetrieveUpdateDestroyAPIView):
    queryset = Todo.objects.all()
    serializer_class = TodoSerializer

# urls.py
urlpatterns = [
    path('todos/', TodoListCreate.as_view(), name='todo-list-create'),
    path('todos/<int:pk>/', TodoDetail.as_view(), name='todo-detail'),
]
```

**Pros:**
- Clean and concise
- Good balance of automation and control
- Easy to understand and maintain

**Cons:**
- Limited to predefined generic patterns

---

### 3. **Mixins with Generic Views** (`todo_3/`)
**Modular Component Approach**

```python
# views.py
from rest_framework import generics, mixins

class TodoList(mixins.ListModelMixin,
               mixins.CreateModelMixin,
               generics.GenericAPIView):
    queryset = Todo.objects.all()
    serializer_class = TodoSerializer

    def get(self, request, *args, **kwargs):
        return self.list(request, *args, **kwargs)

    def post(self, request, *args, **kwargs):
        return self.create(request, *args, **kwargs)
```

**Pros:**
- Highly modular and flexible
- Mix and match functionality as needed
- Good for learning DRF internals

**Cons:**
- More verbose than generic views
- Requires explicit method mapping

---

### 4. **Class-Based APIView** (`todo_4/`)
**Manual Class-Based Implementation**

```python
# views.py
from rest_framework.views import APIView
from rest_framework.response import Response

class TodoList(APIView):
    def get(self, request):
        todos = Todo.objects.all()
        serializer = TodoSerializer(todos, many=True)
        return Response(serializer.data)

    def post(self, request):
        serializer = TodoSerializer(data=request.data)
        if serializer.is_valid():
            serializer.save()
            return Response(serializer.data, status=status.HTTP_201_CREATED)
        return Response(serializer.errors, status=status.HTTP_400_BAD_REQUEST)
```

**Pros:**
- Full control over request/response handling
- Easy to add custom logic
- Clear and explicit

**Cons:**
- More boilerplate code
- Manual error handling required

---

### 5. **Function-Based Views** (`todo_5/`)
**Most Manual Approach**

```python
# views.py
from rest_framework.decorators import api_view
from rest_framework.response import Response

@api_view(['GET', 'POST'])
def todo_list(request):
    if request.method == 'GET':
        todos = Todo.objects.all()
        serializer = TodoSerializer(todos, many=True)
        return Response(serializer.data)
    
    elif request.method == 'POST':
        serializer = TodoSerializer(data=request.data)
        if serializer.is_valid():
            serializer.save()
            return Response(serializer.data, status=status.HTTP_201_CREATED)
        return Response(serializer.errors, status=status.HTTP_400_BAD_REQUEST)
```

**Pros:**
- Most explicit and understandable
- Easy for beginners to follow
- Maximum flexibility

**Cons:**
- Most verbose
- Repetitive code
- Manual handling of everything

## 🔧 Common Components

All implementations share the same:

### Model (`models.py`)
```python
from django.db import models

class Todo(models.Model):
    title = models.CharField(max_length=200)
    completed = models.BooleanField(default=False)
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)

    def __str__(self):
        return self.title
```

### Serializer (`serializers.py`)
```python
from rest_framework import serializers
from .models import Todo

class TodoSerializer(serializers.ModelSerializer):
    class Meta:
        model = Todo
        fields = ['id', 'title', 'completed', 'created_at', 'updated_at']
```

## 📊 Comparison Matrix

| Approach | Code Lines | Flexibility | Learning Curve | Best For |
|----------|------------|-------------|----------------|----------|
| ViewSets | ⭐⭐⭐⭐⭐ | ⭐⭐ | ⭐⭐⭐⭐ | Rapid prototyping |
| Generic Views | ⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐⭐ | Most projects |
| Mixins | ⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐ | Custom requirements |
| APIView | ⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐ | Complex logic |
| Function-Based | ⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | Learning/Simple APIs |

## 🛠️ Setup Instructions

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd python_project
   ```

2. **Set up virtual environment for each project**
   ```bash
   # For each todo project
   cd todo  # or todo_2, todo_3, todo_4, todo_5
   python -m venv .venv
   source .venv/bin/activate  # On Windows: .venv\Scripts\activate
   pip install -r requirements.txt
   ```

3. **Run migrations**
   ```bash
   python manage.py migrate
   ```

4. **Create sample data (optional)**
   ```bash
   python manage.py shell
   ```
   ```python
   from api.models import Todo
   Todo.objects.create(title="Learn Django", completed=False)
   Todo.objects.create(title="Build API", completed=True)
   Todo.objects.create(title="Deploy App", completed=False)
   ```

5. **Run the server**
   ```bash
   python manage.py runserver <port>
   ```

## 🧪 Testing the APIs

You can test any of the implementations using curl:

```bash
# List all todos
curl http://127.0.0.1:8000/api/todos/

# Create a new todo
curl -X POST http://127.0.0.1:8000/api/todos/ \
     -H "Content-Type: application/json" \
     -d '{"title": "New Task", "completed": false}'

# Update a todo
curl -X PUT http://127.0.0.1:8000/api/todos/1/ \
     -H "Content-Type: application/json" \
     -d '{"title": "Updated Task", "completed": true}'

# Delete a todo
curl -X DELETE http://127.0.0.1:8000/api/todos/1/
```

## 📚 Learning Path Recommendation

1. **Start with Function-Based Views** (`todo_5/`) - Understand the basics
2. **Move to Generic Views** (`todo_2/`) - Learn DRF patterns
3. **Explore ViewSets** (`todo/`) - See the power of automation
4. **Try APIView** (`todo_4/`) - Understand full control
5. **Experiment with Mixins** (`todo_3/`) - Learn modular design

## 🤝 Contributing

Feel free to add more implementation approaches or improve existing ones!

## 📄 License

This project is for educational purposes.