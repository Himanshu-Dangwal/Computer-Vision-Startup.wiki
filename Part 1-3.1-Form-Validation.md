## 2. JavaScript function to validate email and required fields before form submission

```javascript
const validateForm = () => {
        const newErrors = {};

        // Validate name
        if (!formData.name.trim()) {
            newErrors.name = 'Name is required';
        }

        // Validate email
        const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
        if (!formData.email) {
            newErrors.email = 'Email is required';
        } else if (!emailRegex.test(formData.email)) {
            newErrors.email = 'Enter a valid email address';
        }

        // Validate message
        if (!formData.message.trim()) {
            newErrors.message = 'Message is required';
        }

        return newErrors;
    };


