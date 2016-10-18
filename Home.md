# libsass-msi-installer

## Downloads

- http://libsass.ocbnet.ch/installer/
- https://ci.appveyor.com/project/sass/libsass-msi-installer

## Tests

After full installation (incl. demo) you can check that everything works
by opening a command shell and chdir to the installation directory.

## Test math plugin

```cmd
cd /D "C:\Program Files\libsass"
psass --plugin-path plugin foo.scss
```

```
foo {
  bar: 0.14112; }
```

## Test glob plugin

Create or edit foo.scss:

```scss
@import "**/lib*.scss";
foo {
 bar: sin(3);
}
```

### Execute

```cmd
cd /D "C:\Program Files\libsass"
psass --plugin-path plugin foo.scss
```

### Output should be:

```css
.lib1 {
  footer: true; }

.lib1 {
  header: true; }

.lib1 {
  deep: true; }

.lib1 {
  global: true; }

.lib1 {
  xyz: true; }

.lib2 {
  footer: true; }

.lib2 {
  header: true; }

foo {
  bar: 0.14112; }
```
