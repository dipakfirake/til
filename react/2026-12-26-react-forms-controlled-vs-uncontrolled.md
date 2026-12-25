# React Forms - Controlled vs Uncontrolled

> _2026-12-26_ | Category: **react**

Two approaches to form handling.

```jsx
// Controlled: React manages state
function LoginForm() {
  const [form, setForm] = useState({ email: '', password: '' });
  const [errors, setErrors] = useState({});
  
  const handleChange = (e) => {
    const { name, value } = e.target;
    setForm(prev => ({ ...prev, [name]: value }));
  };
  
  const handleSubmit = (e) => {
    e.preventDefault();
    const newErrors = {};
    if (!form.email) newErrors.email = 'Required';
    if (form.password.length < 8) newErrors.password = 'Min 8 chars';
    if (Object.keys(newErrors).length) { setErrors(newErrors); return; }
    submitLogin(form);
  };
  
  return (
    <form onSubmit={handleSubmit}>
      <input name="email" value={form.email} onChange={handleChange} />
      {errors.email && <span className="error">{errors.email}</span>}
      <input name="password" type="password" value={form.password} onChange={handleChange} />
      <button type="submit">Login</button>
    </form>
  );
}
```

**Key Takeaway**: Controlled components = React is source of truth. Use libraries like React Hook Form for complex forms.
