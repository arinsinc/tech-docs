# React Components: Best Practices & Key Points

A comprehensive guide to building high-quality React components based on modern patterns and industry standards.

---

## Table of Contents

1. [Component Design Principles](#component-design-principles)
2. [Component Structure](#component-structure)
3. [Props Management](#props-management)
4. [State Management](#state-management)
5. [Side Effects & Lifecycle](#side-effects--lifecycle)
6. [Performance Optimization](#performance-optimization)
7. [Event Handling](#event-handling)
8. [Forms & User Input](#forms--user-input)
9. [Component Patterns](#component-patterns)
10. [Custom Hooks](#custom-hooks)
11. [Error Handling](#error-handling)
12. [Testing & Debugging](#testing--debugging)
13. [Common Pitfalls](#common-pitfalls)

---

## Component Design Principles

### 1. Single Responsibility Principle

**✅ DO:** Each component should have one clear purpose

```jsx
// Good: Focused components
function UserAvatar({ src, alt }) {
  return <img src={src} alt={alt} className="avatar" />;
}

function UserInfo({ name, email }) {
  return (
    <div>
      <h3>{name}</h3>
      <p>{email}</p>
    </div>
  );
}

function UserCard({ user }) {
  return (
    <div className="user-card">
      <UserAvatar src={user.avatar} alt={user.name} />
      <UserInfo name={user.name} email={user.email} />
    </div>
  );
}
```

**❌ DON'T:** Mix multiple concerns in one component

```jsx
// Bad: Too many responsibilities
function UserDashboard({ userId }) {
  // Fetching data
  // Managing multiple states
  // Handling authentication
  // Rendering complex UI
  // Managing form submissions
  // ... 500 lines of code
}
```

### 2. Composition Over Inheritance

**✅ DO:** Use composition to build complex UIs

```jsx
function Dialog({ title, children, footer }) {
  return (
    <div className="dialog">
      <h2>{title}</h2>
      <div className="content">{children}</div>
      <div className="footer">{footer}</div>
    </div>
  );
}

// Compose specific dialogs
function ConfirmDialog({ message, onConfirm, onCancel }) {
  return (
    <Dialog 
      title="Confirm Action"
      footer={
        <>
          <button onClick={onConfirm}>Confirm</button>
          <button onClick={onCancel}>Cancel</button>
        </>
      }
    >
      <p>{message}</p>
    </Dialog>
  );
}
```

### 3. Reusability & DRY (Don't Repeat Yourself)

**✅ DO:** Extract reusable logic into custom hooks or components

```jsx
// Custom hook for reusable logic
function useFormField(initialValue) {
  const [value, setValue] = useState(initialValue);
  const [error, setError] = useState(null);
  
  const handleChange = (e) => {
    setValue(e.target.value);
    setError(null);
  };
  
  return { value, error, setError, handleChange };
}

// Reusable in multiple forms
function LoginForm() {
  const email = useFormField('');
  const password = useFormField('');
  
  return (
    <form>
      <input {...email} type="email" />
      <input {...password} type="password" />
    </form>
  );
}
```

---

## Component Structure

### 1. Use Functional Components

**✅ DO:** Prefer functional components with hooks

```jsx
// Modern approach
function Counter() {
  const [count, setCount] = useState(0);
  
  useEffect(() => {
    document.title = `Count: ${count}`;
  }, [count]);
  
  return (
    <button onClick={() => setCount(count + 1)}>
      Count: {count}
    </button>
  );
}
```

**❌ DON'T:** Use class components for new code

```jsx
// Legacy approach - avoid in new code
class Counter extends React.Component {
  constructor(props) {
    super(props);
    this.state = { count: 0 };
  }
  // ... more boilerplate
}
```

### 2. Component Organization

**✅ DO:** Follow a consistent structure

```jsx
import { useState, useEffect } from 'react';
import PropTypes from 'prop-types';
import './UserProfile.css';

// 1. Constants
const MAX_BIO_LENGTH = 200;

// 2. Helper functions
function truncateBio(bio) {
  return bio.length > MAX_BIO_LENGTH 
    ? bio.slice(0, MAX_BIO_LENGTH) + '...' 
    : bio;
}

// 3. Main component
function UserProfile({ userId }) {
  // State declarations
  const [user, setUser] = useState(null);
  const [loading, setLoading] = useState(true);
  
  // Effects
  useEffect(() => {
    fetchUser(userId).then(setUser).finally(() => setLoading(false));
  }, [userId]);
  
  // Event handlers
  const handleEdit = () => {
    // Handle edit
  };
  
  // Conditional rendering
  if (loading) return <LoadingSpinner />;
  if (!user) return <NotFound />;
  
  // Main render
  return (
    <div className="user-profile">
      <h1>{user.name}</h1>
      <p>{truncateBio(user.bio)}</p>
      <button onClick={handleEdit}>Edit</button>
    </div>
  );
}

// 4. PropTypes
UserProfile.propTypes = {
  userId: PropTypes.string.isRequired
};

// 5. Export
export default UserProfile;
```

### 3. File Structure

```
components/
├── Button/
│   ├── Button.jsx           # Component logic
│   ├── Button.module.css    # Styles
│   ├── Button.test.jsx      # Tests
│   └── index.js             # Export
├── UserCard/
│   ├── UserCard.jsx
│   ├── UserCard.module.css
│   └── index.js
└── shared/
    ├── LoadingSpinner.jsx
    └── ErrorMessage.jsx
```

---

## Props Management

### 1. Props Validation

**✅ DO:** Validate props with PropTypes or TypeScript

```jsx
import PropTypes from 'prop-types';

function UserCard({ name, age, email, isActive, onEdit }) {
  return <div>{/* ... */}</div>;
}

UserCard.propTypes = {
  name: PropTypes.string.isRequired,
  age: PropTypes.number.isRequired,
  email: PropTypes.string,
  isActive: PropTypes.bool,
  onEdit: PropTypes.func
};

UserCard.defaultProps = {
  isActive: false,
  onEdit: () => {}
};
```

### 2. Props Destructuring

**✅ DO:** Destructure props for cleaner code

```jsx
// Good: Clear and concise
function UserCard({ name, email, avatar }) {
  return (
    <div>
      <img src={avatar} alt={name} />
      <h3>{name}</h3>
      <p>{email}</p>
    </div>
  );
}
```

**❌ DON'T:** Access props repeatedly

```jsx
// Bad: Repetitive
function UserCard(props) {
  return (
    <div>
      <img src={props.avatar} alt={props.name} />
      <h3>{props.name}</h3>
      <p>{props.email}</p>
    </div>
  );
}
```

### 3. Props Spreading

**✅ DO:** Use spread operator judiciously

```jsx
// Good: Useful for wrapper components
function CustomInput(props) {
  return <input {...props} className="custom-input" />;
}

// Good: Separate known props
function Button({ variant, children, ...restProps }) {
  return (
    <button {...restProps} className={`btn btn-${variant}`}>
      {children}
    </button>
  );
}
```

### 4. Immutability

**✅ DO:** Never mutate props

```jsx
// Good: Props are read-only
function Component({ user }) {
  const updatedUser = { ...user, name: 'New Name' };
  return <div>{updatedUser.name}</div>;
}
```

**❌ DON'T:** Modify props directly

```jsx
// Bad: Mutating props
function Component({ user }) {
  user.name = 'New Name'; // ERROR!
  return <div>{user.name}</div>;
}
```

---

## State Management

### 1. useState Best Practices

**✅ DO:** Use multiple state variables for independent data

```jsx
function UserForm() {
  const [name, setName] = useState('');
  const [email, setEmail] = useState('');
  const [age, setAge] = useState(0);
  
  // Each state is independent and clear
}
```

**✅ DO:** Use object state for related data

```jsx
function UserForm() {
  const [user, setUser] = useState({
    name: '',
    email: '',
    age: 0
  });
  
  const updateField = (field, value) => {
    setUser(prev => ({ ...prev, [field]: value }));
  };
}
```

### 2. Functional Updates

**✅ DO:** Use functional updates when depending on previous state

```jsx
// Good: Always uses latest state
function Counter() {
  const [count, setCount] = useState(0);
  
  const increment = () => {
    setCount(prev => prev + 1);
    setCount(prev => prev + 1); // Correctly adds 2
  };
  
  return <button onClick={increment}>+2</button>;
}
```

**❌ DON'T:** Update state based on current state value

```jsx
// Bad: May not work correctly
function Counter() {
  const [count, setCount] = useState(0);
  
  const increment = () => {
    setCount(count + 1);
    setCount(count + 1); // Still only adds 1!
  };
}
```

### 3. State Colocation

**✅ DO:** Keep state as local as possible

```jsx
// Good: State only where needed
function Form() {
  return (
    <div>
      <NameInput />  {/* Has its own name state */}
      <EmailInput /> {/* Has its own email state */}
    </div>
  );
}

function NameInput() {
  const [name, setName] = useState('');
  return <input value={name} onChange={e => setName(e.target.value)} />;
}
```

### 4. Derived State

**✅ DO:** Calculate values during render

```jsx
// Good: No unnecessary state
function FilteredList({ items, filter }) {
  // Derive filtered items
  const filteredItems = items.filter(item => 
    item.name.includes(filter)
  );
  
  return (
    <ul>
      {filteredItems.map(item => <li key={item.id}>{item.name}</li>)}
    </ul>
  );
}
```

**❌ DON'T:** Store derived values in state

```jsx
// Bad: Redundant state
function FilteredList({ items, filter }) {
  const [filteredItems, setFilteredItems] = useState([]);
  
  useEffect(() => {
    setFilteredItems(items.filter(item => item.name.includes(filter)));
  }, [items, filter]);
  
  // Unnecessary complexity
}
```

### 5. Complex State with useReducer

**✅ DO:** Use useReducer for complex state logic

```jsx
const initialState = {
  username: '',
  email: '',
  errors: {},
  isSubmitting: false
};

function formReducer(state, action) {
  switch (action.type) {
    case 'SET_FIELD':
      return {
        ...state,
        [action.field]: action.value,
        errors: { ...state.errors, [action.field]: null }
      };
    case 'SET_ERRORS':
      return { ...state, errors: action.errors, isSubmitting: false };
    case 'SUBMIT_START':
      return { ...state, isSubmitting: true };
    case 'SUBMIT_SUCCESS':
      return initialState;
    default:
      return state;
  }
}

function RegistrationForm() {
  const [state, dispatch] = useReducer(formReducer, initialState);
  
  const handleChange = (field, value) => {
    dispatch({ type: 'SET_FIELD', field, value });
  };
  
  const handleSubmit = async (e) => {
    e.preventDefault();
    dispatch({ type: 'SUBMIT_START' });
    
    try {
      await register(state);
      dispatch({ type: 'SUBMIT_SUCCESS' });
    } catch (error) {
      dispatch({ type: 'SET_ERRORS', errors: error.errors });
    }
  };
  
  return <form onSubmit={handleSubmit}>{/* Form fields */}</form>;
}
```

---

## Side Effects & Lifecycle

### 1. useEffect Dependencies

**✅ DO:** Include all dependencies

```jsx
function UserProfile({ userId }) {
  const [user, setUser] = useState(null);
  
  useEffect(() => {
    fetchUser(userId).then(setUser);
  }, [userId]); // Correct dependencies
  
  return <div>{user?.name}</div>;
}
```

**❌ DON'T:** Ignore dependency warnings

```jsx
// Bad: Missing dependencies
useEffect(() => {
  fetchUser(userId).then(setUser);
}, []); // userId should be included!
```

### 2. Cleanup Functions

**✅ DO:** Always cleanup side effects

```jsx
// Good: Cleanup subscriptions
function ChatRoom({ roomId }) {
  useEffect(() => {
    const connection = createConnection(roomId);
    connection.connect();
    
    return () => {
      connection.disconnect(); // Cleanup
    };
  }, [roomId]);
}

// Good: Cleanup timers
function Timer() {
  const [seconds, setSeconds] = useState(0);
  
  useEffect(() => {
    const interval = setInterval(() => {
      setSeconds(s => s + 1);
    }, 1000);
    
    return () => clearInterval(interval); // Cleanup
  }, []);
}

// Good: Cleanup event listeners
function WindowSize() {
  const [size, setSize] = useState({ width: 0, height: 0 });
  
  useEffect(() => {
    const handleResize = () => {
      setSize({ width: window.innerWidth, height: window.innerHeight });
    };
    
    window.addEventListener('resize', handleResize);
    return () => window.removeEventListener('resize', handleResize);
  }, []);
}
```

### 3. Async Operations in useEffect

**✅ DO:** Handle async operations properly

```jsx
// Good: Using async/await correctly
function UserProfile({ userId }) {
  const [user, setUser] = useState(null);
  const [loading, setLoading] = useState(true);
  
  useEffect(() => {
    let isCancelled = false;
    
    const fetchUser = async () => {
      setLoading(true);
      try {
        const data = await fetch(`/api/users/${userId}`).then(r => r.json());
        if (!isCancelled) {
          setUser(data);
        }
      } catch (error) {
        if (!isCancelled) {
          console.error(error);
        }
      } finally {
        if (!isCancelled) {
          setLoading(false);
        }
      }
    };
    
    fetchUser();
    
    return () => {
      isCancelled = true; // Prevent state updates on unmount
    };
  }, [userId]);
}
```

**❌ DON'T:** Make useEffect callback async directly

```jsx
// Bad: useEffect callback cannot be async
useEffect(async () => {
  const data = await fetchData(); // ERROR!
  setData(data);
}, []);
```

### 4. Effect Optimization

**✅ DO:** Split unrelated effects

```jsx
// Good: Separate effects for separate concerns
function Component({ userId, theme }) {
  // Effect for user data
  useEffect(() => {
    fetchUser(userId).then(setUser);
  }, [userId]);
  
  // Effect for theme
  useEffect(() => {
    document.body.className = theme;
  }, [theme]);
}
```

**❌ DON'T:** Combine unrelated effects

```jsx
// Bad: Mixed concerns
function Component({ userId, theme }) {
  useEffect(() => {
    fetchUser(userId).then(setUser);
    document.body.className = theme;
  }, [userId, theme]); // Both trigger both operations
}
```

---

## Performance Optimization

### 1. React.memo

**✅ DO:** Memoize expensive components

```jsx
// Prevents re-renders when props haven't changed
const ExpensiveList = React.memo(({ items, onItemClick }) => {
  console.log('ExpensiveList rendered');
  
  return (
    <ul>
      {items.map(item => (
        <li key={item.id} onClick={() => onItemClick(item)}>
          {item.name}
        </li>
      ))}
    </ul>
  );
});

// Custom comparison function
const UserCard = React.memo(
  ({ user }) => <div>{user.name}</div>,
  (prevProps, nextProps) => prevProps.user.id === nextProps.user.id
);
```

### 2. useCallback

**✅ DO:** Memoize callback functions passed to memoized children

```jsx
function ParentComponent() {
  const [count, setCount] = useState(0);
  const [items, setItems] = useState([]);
  
  // Memoize callback
  const handleItemClick = useCallback((item) => {
    console.log('Item clicked:', item);
  }, []); // No dependencies = never recreated
  
  return (
    <div>
      <button onClick={() => setCount(count + 1)}>Count: {count}</button>
      <ExpensiveList items={items} onItemClick={handleItemClick} />
    </div>
  );
}
```

**⚠️ NOTE:** Don't use useCallback everywhere - it has overhead

```jsx
// Bad: Unnecessary memoization
function Counter() {
  const [count, setCount] = useState(0);
  
  // Unnecessary - no memoized children
  const increment = useCallback(() => {
    setCount(c => c + 1);
  }, []);
  
  return <button onClick={increment}>{count}</button>;
}
```

### 3. useMemo

**✅ DO:** Memoize expensive calculations

```jsx
function SearchResults({ items, query }) {
  // Only recalculate when items or query changes
  const filteredItems = useMemo(() => {
    console.log('Filtering items...');
    return items.filter(item => 
      item.name.toLowerCase().includes(query.toLowerCase())
    );
  }, [items, query]);
  
  return (
    <ul>
      {filteredItems.map(item => <li key={item.id}>{item.name}</li>)}
    </ul>
  );
}
```

**⚠️ NOTE:** Don't memoize cheap calculations

```jsx
// Bad: Unnecessary memoization
const sum = useMemo(() => a + b, [a, b]); // Overkill for simple math
```

### 4. Code Splitting & Lazy Loading

**✅ DO:** Split large components

```jsx
import { lazy, Suspense } from 'react';

// Lazy load heavy components
const HeavyComponent = lazy(() => import('./HeavyComponent'));
const Dashboard = lazy(() => import('./Dashboard'));

function App() {
  return (
    <Suspense fallback={<LoadingSpinner />}>
      <Routes>
        <Route path="/dashboard" element={<Dashboard />} />
        <Route path="/heavy" element={<HeavyComponent />} />
      </Routes>
    </Suspense>
  );
}
```

### 5. Virtualization

**✅ DO:** Virtualize long lists

```jsx
import { FixedSizeList } from 'react-window';

function LargeList({ items }) {
  const Row = ({ index, style }) => (
    <div style={style}>
      {items[index].name}
    </div>
  );
  
  return (
    <FixedSizeList
      height={600}
      itemCount={items.length}
      itemSize={35}
      width="100%"
    >
      {Row}
    </FixedSizeList>
  );
}
```

---

## Event Handling

### 1. Event Handler Naming

**✅ DO:** Use clear, consistent naming

```jsx
function Form() {
  const handleSubmit = (e) => { /* ... */ };
  const handleChange = (e) => { /* ... */ };
  const handleClick = (e) => { /* ... */ };
  
  // Prefix with 'handle' for event handlers
}
```

### 2. Prevent Default Behavior

**✅ DO:** Prevent default when needed

```jsx
function Form() {
  const handleSubmit = (e) => {
    e.preventDefault(); // Prevent page reload
    // Submit logic
  };
  
  return <form onSubmit={handleSubmit}>{/* ... */}</form>;
}
```

### 3. Event Handler Arguments

**✅ DO:** Use inline functions for passing arguments

```jsx
function List({ items, onItemDelete }) {
  return (
    <ul>
      {items.map(item => (
        <li key={item.id}>
          {item.name}
          <button onClick={() => onItemDelete(item.id)}>Delete</button>
        </li>
      ))}
    </ul>
  );
}
```

**Alternative:** Use data attributes for better performance with many items

```jsx
function List({ items, onItemDelete }) {
  const handleDelete = (e) => {
    const id = e.currentTarget.dataset.id;
    onItemDelete(id);
  };
  
  return (
    <ul>
      {items.map(item => (
        <li key={item.id}>
          {item.name}
          <button data-id={item.id} onClick={handleDelete}>Delete</button>
        </li>
      ))}
    </ul>
  );
}
```

### 4. Debouncing Events

**✅ DO:** Debounce frequent events

```jsx
function SearchBox({ onSearch }) {
  const [query, setQuery] = useState('');
  
  // Debounce search
  useEffect(() => {
    const timer = setTimeout(() => {
      onSearch(query);
    }, 500);
    
    return () => clearTimeout(timer);
  }, [query, onSearch]);
  
  return (
    <input 
      value={query}
      onChange={(e) => setQuery(e.target.value)}
      placeholder="Search..."
    />
  );
}
```

---

## Forms & User Input

### 1. Controlled Components

**✅ DO:** Use controlled components for form inputs

```jsx
function RegistrationForm() {
  const [formData, setFormData] = useState({
    username: '',
    email: '',
    password: ''
  });
  
  const handleChange = (e) => {
    const { name, value } = e.target;
    setFormData(prev => ({ ...prev, [name]: value }));
  };
  
  const handleSubmit = (e) => {
    e.preventDefault();
    // Submit form data
  };
  
  return (
    <form onSubmit={handleSubmit}>
      <input
        name="username"
        value={formData.username}
        onChange={handleChange}
      />
      <input
        name="email"
        type="email"
        value={formData.email}
        onChange={handleChange}
      />
      <input
        name="password"
        type="password"
        value={formData.password}
        onChange={handleChange}
      />
      <button type="submit">Register</button>
    </form>
  );
}
```

### 2. Form Validation

**✅ DO:** Validate user input

```jsx
function LoginForm() {
  const [email, setEmail] = useState('');
  const [password, setPassword] = useState('');
  const [errors, setErrors] = useState({});
  
  const validate = () => {
    const newErrors = {};
    
    if (!email) {
      newErrors.email = 'Email is required';
    } else if (!/\S+@\S+\.\S+/.test(email)) {
      newErrors.email = 'Email is invalid';
    }
    
    if (!password) {
      newErrors.password = 'Password is required';
    } else if (password.length < 8) {
      newErrors.password = 'Password must be at least 8 characters';
    }
    
    return newErrors;
  };
  
  const handleSubmit = (e) => {
    e.preventDefault();
    
    const validationErrors = validate();
    if (Object.keys(validationErrors).length > 0) {
      setErrors(validationErrors);
      return;
    }
    
    // Submit form
    submitLogin({ email, password });
  };
  
  return (
    <form onSubmit={handleSubmit}>
      <div>
        <input
          type="email"
          value={email}
          onChange={(e) => setEmail(e.target.value)}
        />
        {errors.email && <span className="error">{errors.email}</span>}
      </div>
      
      <div>
        <input
          type="password"
          value={password}
          onChange={(e) => setPassword(e.target.value)}
        />
        {errors.password && <span className="error">{errors.password}</span>}
      </div>
      
      <button type="submit">Login</button>
    </form>
  );
}
```

### 3. Uncontrolled Components with Refs

**✅ DO:** Use refs for simple form handling (when appropriate)

```jsx
function SimpleForm() {
  const nameRef = useRef();
  const emailRef = useRef();
  
  const handleSubmit = (e) => {
    e.preventDefault();
    console.log({
      name: nameRef.current.value,
      email: emailRef.current.value
    });
  };
  
  return (
    <form onSubmit={handleSubmit}>
      <input ref={nameRef} defaultValue="John" />
      <input ref={emailRef} type="email" />
      <button type="submit">Submit</button>
    </form>
  );
}
```

---

## Component Patterns

### 1. Container/Presentational Pattern

**✅ DO:** Separate logic from presentation

```jsx
// Presentational Component (UI only)
function UserListView({ users, loading, error, onUserClick }) {
  if (loading) return <LoadingSpinner />;
  if (error) return <ErrorMessage error={error} />;
  
  return (
    <ul>
      {users.map(user => (
        <li key={user.id} onClick={() => onUserClick(user)}>
          {user.name}
        </li>
      ))}
    </ul>
  );
}

// Container Component (Logic)
function UserListContainer() {
  const [users, setUsers] = useState([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);
  
  useEffect(() => {
    fetchUsers()
      .then(setUsers)
      .catch(setError)
      .finally(() => setLoading(false));
  }, []);
  
  const handleUserClick = (user) => {
    navigate(`/users/${user.id}`);
  };
  
  return (
    <UserListView
      users={users}
      loading={loading}
      error={error}
      onUserClick={handleUserClick}
    />
  );
}
```

### 2. Compound Components

**✅ DO:** Create flexible, composable APIs

```jsx
// Compound component pattern
const Tab = {
  Container: ({ children, value, onChange }) => {
    return (
      <TabContext.Provider value={{ value, onChange }}>
        <div className="tabs">{children}</div>
      </TabContext.Provider>
    );
  },
  
  List: ({ children }) => (
    <div className="tab-list">{children}</div>
  ),
  
  Item: ({ value, children }) => {
    const { value: selectedValue, onChange } = useContext(TabContext);
    return (
      <button
        className={selectedValue === value ? 'active' : ''}
        onClick={() => onChange(value)}
      >
        {children}
      </button>
    );
  },
  
  Panel: ({ value, children }) => {
    const { value: selectedValue } = useContext(TabContext);
    return selectedValue === value ? <div>{children}</div> : null;
  }
};

// Usage
function App() {
  const [tab, setTab] = useState('home');
  
  return (
    <Tab.Container value={tab} onChange={setTab}>
      <Tab.List>
        <Tab.Item value="home">Home</Tab.Item>
        <Tab.Item value="profile">Profile</Tab.Item>
        <Tab.Item value="settings">Settings</Tab.Item>
      </Tab.List>
      
      <Tab.Panel value="home"><HomePage /></Tab.Panel>
      <Tab.Panel value="profile"><ProfilePage /></Tab.Panel>
      <Tab.Panel value="settings"><SettingsPage /></Tab.Panel>
    </Tab.Container>
  );
}
```

### 3. Render Props

**✅ DO:** Use render props for flexible component sharing

```jsx
function DataFetcher({ url, render }) {
  const [data, setData] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);
  
  useEffect(() => {
    fetch(url)
      .then(r => r.json())
      .then(setData)
      .catch(setError)
      .finally(() => setLoading(false));
  }, [url]);
  
  return render({ data, loading, error });
}

// Usage
function App() {
  return (
    <DataFetcher
      url="/api/users"
      render={({ data, loading, error }) => {
        if (loading) return <div>Loading...</div>;
        if (error) return <div>Error: {error.message}</div>;
        return <UserList users={data} />;
      }}
    />
  );
}
```

### 4. Higher-Order Components (HOCs)

**✅ DO:** Use HOCs to share component logic

```jsx
// HOC for authentication
function withAuth(Component) {
  return function AuthenticatedComponent(props) {
    const { user, loading } = useAuth();
    
    if (loading) return <LoadingSpinner />;
    if (!user) return <Navigate to="/login" />;
    
    return <Component {...props} user={user} />;
  };
}

// Usage
function Dashboard({ user }) {
  return <div>Welcome, {user.name}!</div>;
}

const ProtectedDashboard = withAuth(Dashboard);
```

---

## Custom Hooks

### 1. Hook Naming Convention

**✅ DO:** Always prefix with "use"

```jsx
function useWindowSize() { /* ... */ }
function useLocalStorage() { /* ... */ }
function useFetch() { /* ... */ }
```

### 2. Extract Reusable Logic

**✅ DO:** Create custom hooks for reusable logic

```jsx
// Custom hook for form fields
function useFormField(initialValue) {
  const [value, setValue] = useState(initialValue);
  const [error, setError] = useState(null);
  
  const handleChange = (e) => {
    setValue(e.target.value);
    setError(null);
  };
  
  const validate = (validator) => {
    const validationError = validator(value);
    setError(validationError);
    return !validationError;
  };
  
  return {
    value,
    error,
    onChange: handleChange,
    validate,
    reset: () => setValue(initialValue)
  };
}

// Usage
function LoginForm() {
  const email = useFormField('');
  const password = useFormField('');
  
  const handleSubmit = (e) => {
    e.preventDefault();
    
    const isEmailValid = email.validate(v => 
      !v ? 'Email required' : null
    );
    const isPasswordValid = password.validate(v => 
      !v ? 'Password required' : null
    );
    
    if (isEmailValid && isPasswordValid) {
      login(email.value, password.value);
    }
  };
  
  return (
    <form onSubmit={handleSubmit}>
      <input type="email" {...email} />
      {email.error && <span>{email.error}</span>}
      
      <input type="password" {...password} />
      {password.error && <span>{password.error}</span>}
      
      <button type="submit">Login</button>
    </form>
  );
}
```

### 3. Common Custom Hooks

```jsx
// useToggle - Toggle boolean state
function useToggle(initialValue = false) {
  const [value, setValue] = useState(initialValue);
  const toggle = useCallback(() => setValue(v => !v), []);
  return [value, toggle];
}

// useDebounce - Debounce a value
function useDebounce(value, delay) {
  const [debouncedValue, setDebouncedValue] = useState(value);
  
  useEffect(() => {
    const timer = setTimeout(() => setDebouncedValue(value), delay);
    return () => clearTimeout(timer);
  }, [value, delay]);
  
  return debouncedValue;
}

// useLocalStorage - Sync state with localStorage
function useLocalStorage(key, initialValue) {
  const [value, setValue] = useState(() => {
    const stored = localStorage.getItem(key);
    return stored ? JSON.parse(stored) : initialValue;
  });
  
  useEffect(() => {
    localStorage.setItem(key, JSON.stringify(value));
  }, [key, value]);
  
  return [value, setValue];
}

// usePrevious - Track previous value
function usePrevious(value) {
  const ref = useRef();
  useEffect(() => {
    ref.current = value;
  }, [value]);
  return ref.current;
}

// useFetch - Data fetching
function useFetch(url) {
  const [data, setData] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);
  
  useEffect(() => {
    let isCancelled = false;
    
    setLoading(true);
    fetch(url)
      .then(r => r.json())
      .then(data => {
        if (!isCancelled) {
          setData(data);
          setError(null);
        }
      })
      .catch(err => {
        if (!isCancelled) {
          setError(err);
        }
      })
      .finally(() => {
        if (!isCancelled) {
          setLoading(false);
        }
      });
    
    return () => {
      isCancelled = true;
    };
  }, [url]);
  
  return { data, loading, error };
}
```

---

## Error Handling

### 1. Error Boundaries

**✅ DO:** Use error boundaries to catch rendering errors

```jsx
class ErrorBoundary extends React.Component {
  constructor(props) {
    super(props);
    this.state = { hasError: false, error: null };
  }
  
  static getDerivedStateFromError(error) {
    return { hasError: true };
  }
  
  componentDidCatch(error, errorInfo) {
    console.error('Error caught:', error, errorInfo);
    // Log to error reporting service
    logErrorToService(error, errorInfo);
  }
  
  render() {
    if (this.state.hasError) {
      return (
        <div className="error-container">
          <h1>Something went wrong</h1>
          <button onClick={() => this.setState({ hasError: false })}>
            Try again
          </button>
        </div>
      );
    }
    
    return this.props.children;
  }
}

// Usage
function App() {
  return (
    <ErrorBoundary>
      <UserProfile />
      <PostsList />
    </ErrorBoundary>
  );
}
```

### 2. Error Handling in Event Handlers

**✅ DO:** Handle errors in async event handlers

```jsx
function Form() {
  const [error, setError] = useState(null);
  const [submitting, setSubmitting] = useState(false);
  
  const handleSubmit = async (e) => {
    e.preventDefault();
    setSubmitting(true);
    setError(null);
    
    try {
      await submitForm(formData);
      // Success handling
    } catch (err) {
      setError(err.message);
    } finally {
      setSubmitting(false);
    }
  };
  
  return (
    <form onSubmit={handleSubmit}>
      {error && <div className="error">{error}</div>}
      <button disabled={submitting}>
        {submitting ? 'Submitting...' : 'Submit'}
      </button>
    </form>
  );
}
```

### 3. Graceful Degradation

**✅ DO:** Provide fallback UI for errors

```jsx
function UserProfile({ userId }) {
  const { data: user, loading, error } = useFetch(`/api/users/${userId}`);
  
  if (loading) {
    return <LoadingSpinner />;
  }
  
  if (error) {
    return (
      <div className="error-state">
        <p>Failed to load user profile</p>
        <button onClick={() => window.location.reload()}>
          Retry
        </button>
      </div>
    );
  }
  
  if (!user) {
    return <div>User not found</div>;
  }
  
  return <div>{user.name}</div>;
}
```

---

## Testing & Debugging

### 1. Component Testing Structure

**✅ DO:** Write testable components

```jsx
// Component
export function Counter({ initialCount = 0, onCountChange }) {
  const [count, setCount] = useState(initialCount);
  
  const increment = () => {
    const newCount = count + 1;
    setCount(newCount);
    onCountChange?.(newCount);
  };
  
  return (
    <div>
      <span data-testid="count">{count}</span>
      <button data-testid="increment" onClick={increment}>
        +
      </button>
    </div>
  );
}

// Test
import { render, screen, fireEvent } from '@testing-library/react';

test('increments counter', () => {
  const handleChange = jest.fn();
  render(<Counter initialCount={0} onCountChange={handleChange} />);
  
  const button = screen.getByTestId('increment');
  fireEvent.click(button);
  
  expect(screen.getByTestId('count')).toHaveTextContent('1');
  expect(handleChange).toHaveBeenCalledWith(1);
});
```

### 2. DisplayName for Debugging

**✅ DO:** Set displayName for better debugging

```jsx
const MemoizedComponent = React.memo(function MyComponent(props) {
  return <div>{props.name}</div>;
});
MemoizedComponent.displayName = 'MyComponent';

// HOCs
function withAuth(Component) {
  const AuthComponent = (props) => {
    // ...
  };
  AuthComponent.displayName = `withAuth(${Component.displayName || Component.name})`;
  return AuthComponent;
}
```

### 3. React DevTools

**✅ DO:** Use React DevTools for debugging

```jsx
// Add meaningful names
function UserList() {
  // DevTools will show "UserList"
}

// Use key prop for lists
{users.map(user => (
  <UserCard key={user.id} user={user} />
))}
```

---

## Common Pitfalls

### 1. Keys in Lists

**❌ DON'T:** Use index as key

```jsx
// Bad: Index as key causes issues with reordering
{items.map((item, index) => (
  <div key={index}>{item.name}</div>
))}
```

**✅ DO:** Use stable, unique IDs

```jsx
// Good: Unique ID as key
{items.map(item => (
  <div key={item.id}>{item.name}</div>
))}
```

### 2. Defining Components Inside Components

**❌ DON'T:** Define components inside other components

```jsx
// Bad: Recreated on every render
function Parent() {
  function Child() {
    return <div>Child</div>;
  }
  return <Child />;
}
```

**✅ DO:** Define components at top level

```jsx
// Good: Defined once
function Child() {
  return <div>Child</div>;
}

function Parent() {
  return <Child />;
}
```

### 3. Mutating State

**❌ DON'T:** Mutate state directly

```jsx
// Bad: Direct mutation
const [user, setUser] = useState({ name: 'John', age: 30 });
user.age = 31; // ERROR!
setUser(user); // Won't trigger re-render
```

**✅ DO:** Create new objects

```jsx
// Good: Create new object
setUser(prevUser => ({ ...prevUser, age: 31 }));
```

### 4. Missing Cleanup

**❌ DON'T:** Forget to cleanup

```jsx
// Bad: Memory leak
useEffect(() => {
  const interval = setInterval(() => {
    console.log('tick');
  }, 1000);
  // Missing cleanup!
}, []);
```

**✅ DO:** Always cleanup

```jsx
// Good: Cleanup interval
useEffect(() => {
  const interval = setInterval(() => {
    console.log('tick');
  }, 1000);
  
  return () => clearInterval(interval);
}, []);
```

### 5. Unnecessary Re-renders

**❌ DON'T:** Create new objects/functions in render

```jsx
// Bad: New object/function on every render
function Parent() {
  return <Child style={{ margin: 10 }} onClick={() => {}} />;
}
```

**✅ DO:** Memoize or move outside

```jsx
// Good: Stable references
const style = { margin: 10 };

function Parent() {
  const handleClick = useCallback(() => {}, []);
  return <Child style={style} onClick={handleClick} />;
}
```

---

## Quick Reference Checklist

### Component Design
- ✅ Single responsibility per component
- ✅ Use functional components with hooks
- ✅ Composition over inheritance
- ✅ Meaningful component and prop names
- ✅ PropTypes or TypeScript for type safety

### State Management
- ✅ Keep state as local as possible
- ✅ Use functional updates for state based on previous state
- ✅ Derive values instead of storing in state
- ✅ Use useReducer for complex state logic
- ✅ Lift state up when needed

### Side Effects
- ✅ Include all dependencies in useEffect
- ✅ Always cleanup subscriptions and timers
- ✅ Handle async operations properly
- ✅ Cancel requests on unmount

### Performance
- ✅ Use React.memo for expensive components
- ✅ Use useCallback for memoized callbacks
- ✅ Use useMemo for expensive calculations
- ✅ Code split large components
- ✅ Virtualize long lists

### Error Handling
- ✅ Use error boundaries for rendering errors
- ✅ Handle async errors in event handlers
- ✅ Provide fallback UI
- ✅ Log errors to monitoring service

### Best Practices
- ✅ Use unique, stable keys in lists
- ✅ Don't define components inside components
- ✅ Never mutate props or state
- ✅ Follow consistent naming conventions
- ✅ Write tests for components
- ✅ Use meaningful displayNames
- ✅ Keep components focused and simple

---

## Additional Resources

- [React Official Documentation](https://react.dev)
- [React TypeScript Cheatsheet](https://react-typescript-cheatsheet.netlify.app/)
- [React Patterns](https://reactpatterns.com/)
- [Kent C. Dodds Blog](https://kentcdodds.com/blog)

---

**Last Updated:** February 28, 2026  
**Version:** 1.0
