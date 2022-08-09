## breadcrumb

```
<nav className="breadcrumb">
  <ol className="conteiner breadcrumb__list">
    <li className="breadcrumb__list__item" key={`path${path}`}>
      { path==='' && <NavLink to="/">Home</NavLink>}
      { path!=='' && <NavLink to={`${route}`}>/ {path.replaceAll('-', ' ')}</NavLink>}
    </li>
  </ol>
</nav>
```