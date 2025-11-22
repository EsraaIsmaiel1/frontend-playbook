# Types vs Interfaces

### Use `type` when:
- Creating unions
- Working with primitives
- Creating function signatures

### Use `interface` when:
- Extending objects
- Declaring component props
- Using classes

### Example
type Status = 'active' | 'pending' | 'disabled';

interface User {
id: string;
name: string;
}

