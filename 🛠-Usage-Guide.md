## 🛠 Usage Guide

### 🔤 Property Mapping

```csharp
FileContents = "Student: {{ StudentName }}, Age: {{ Age }}"
```

Outputs:

```
Student: Alice, Age: 22
```

---

### 🎨 Format Filters

Use format filters like `uppercase`, `lowercase`, `titlecase`, `length`.

```csharp
FileContents = "Uppercase: {{ StudentName:uppercase }}, Length: {{ StudentName:length }}"
```

Outputs:

```
Uppercase: ALICE, Length: 5
```

---

### ✅ Conditionals (`if`)

```csharp
FileContents = @"
{{ if Age >= 18 }}
Adult
{{ else }}
Minor
{{ end }}"
```

Outputs:

```
Adult
```

---

### 🔁 Loops (`foreach`)

Supports `IEnumerable` properties like Lists and Arrays:

```csharp
public class StudentGroup
{
    public List<string> Names { get; set; }
}

FileContents = @"
{{ foreach name in Names }}
- {{ name }}
{{ end }}"
```

Outputs:

```
- Alice
- Bob
- Charlie
```

---

### 🧠 Advanced: Nested Properties

```csharp
public class School
{
    public Student HeadStudent { get; set; }
}

FileContents = "Head: {{ HeadStudent.StudentName:titlecase }}"
```

Outputs:

```
Head: Alice
```
