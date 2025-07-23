## 📦 Installation & Setup

### 1. Install via NuGet

```bash
dotnet add package ObjectSemantics
```

Or via the NuGet Package Manager UI in Visual Studio.

---

### 2. Basic Setup

Define your model:

```csharp
public class Student
{
    public string StudentName { get; set; }
    public int Age { get; set; }
}
```

Create a template and render it:

```csharp
var student = new Student { StudentName = "Alice", Age = 22 };

var template = new ObjectSemanticsTemplate
{
    FileContents = "Student: {{ StudentName }}, Age: {{ Age }}"
};

string result = template.Map(student);
// Output: "Student: Alice, Age: 22"
```

---