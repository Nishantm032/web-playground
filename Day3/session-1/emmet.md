## Emmet Practice

---

### Before

ul>li.item$\*5

### After

```html
<ul>
  <li class="item1"></li>
  <li class="item2"></li>
  <li class="item3"></li>
  <li class="item4"></li>
  <li class="item5"></li>
</ul>
```

### Before

form>label+input[type=email]+button{Submit}

### After

```html
<form>
  <label></label>
  <input type="email" />
  <button>Submit</button>
</form>
```

### Before

div>(header>ul>li\*2>a)+footer>p

### After

```html
<div>
  <header>
    <ul>
      <li><a href=""></a></li>
      <li><a href=""></a></li>
    </ul>
  </header>
  <footer>
    <p></p>
  </footer>
</div>
(div>dl>(dt+dd)*3)+footer>p
<div>
  <dl>
    <dt></dt>
    <dd></dd>
    <dt></dt>
    <dd></dd>
    <dt></dt>
    <dd></dd>
  </dl>
</div>
<footer>
  <p></p>
</footer>
```

### Before

header>nav>ul>li\*4>a

### After

```html
<header>
  <nav>
    <ul>
      <li><a href=""></a></li>
      <li><a href=""></a></li>
      <li><a href=""></a></li>
      <li><a href=""></a></li>
    </ul>
  </nav>
</header>
```

### Before

h$[title=item$]{Header $}\*3

### After

```html
<h1 title="item1">Header 1</h1>
<h2 title="item2">Header 2</h2>
<h3 title="item3">Header 3</h3>
ul>li.item$$$*5
```

### Before

table>.row>.col

### After

```html
<table>
  <tr class="row">
    <td class="col"></td>
  </tr>
</table>
```

### Before

(div>dl>(dt+dd)\*3)+footer>p

### After

```html
<div>
  <dl>
    <dt></dt>
    <dd></dd>
    <dt></dt>
    <dd></dd>
    <dt></dt>
    <dd></dd>
  </dl>
</div>
<footer>
  <p></p>
</footer>
```
