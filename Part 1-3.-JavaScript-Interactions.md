# JavaScript Interactions

## 1. Dynamic Menu Realignment
**JavaScript** is used with **Bootstrap** to make the navigation menu responsive, realigning it dynamically when the screen size changes (from desktop to mobile). This ensures a smooth user experience across devices.

```javascript
window.addEventListener('resize', () => {
  if (window.innerWidth < 768) {
    document.querySelector('.navbar-collapse').classList.add('collapse');
  } else {
    document.querySelector('.navbar-collapse').classList.remove('collapse');
  }
});

