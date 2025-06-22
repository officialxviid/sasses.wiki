<blockquote>
    ✨ <strong>Provides Sass mixins and functions to standardize exception messages.</strong>
</blockquote>

<a href="https://www.npmjs.com/package/@sasses/throw"><img alt="Version" src="https://img.shields.io/npm/v/%40sasses%2Fthrow"/></a>
<a href="https://github.com/officialxviid/sasses/blob/main/LICENSE"><img alt="License" src="https://img.shields.io/github/license/officialxviid/sasses"/></a>

<h1>Getting Started</h1>

<h2>Installation</h2>

<h3>Node Package Manager (NPM)</h3>

```bash
npm i @sasses/throw
```

<h2>How to Use</h2>
<p>Use the package like any other Sass module:</p>

```scss
@use "@sasses/throw";
```

<p>If you are not using the Sass <a href="https://sass-lang.com/documentation/js-api/classes/nodepackageimporter/">Node.js package importer</a>, you may need to include the full path name:</p>

```scss
// This is only an example, your path may be different
@use "../node_modules/@sasses/throw";
```

<p>Depending on your setup, you may need to configure <code>node_modules</code> as include path:</p>

```js
const sass = require('sass');

sass.compile(filePath, {
  loadPaths: ['node_modules']
});
```

<h1>Mixins</h1>

<h2>Exception Mixin</h2>

```scss
throw.exception($message, $source: null, $catch: false);
// or
throw-exception($message, $source: null, $catch: false);
```

<p>Use in place of <code>@error</code> statements inside mixins or other control structures with CSS output (not functions).</p>
<p>When the <code>$catch</code> parameter is set, the function will output errors as comments without stopping compilation.</p>

<h3>Parameters</h3>
<dl>
    <dt>
        <code>$message</code>
    </dt>
    <dd>
        The error message to report.
    </dd>
    <dd>
        <strong><i>Type</i>:</strong> <a target="_blank" href="https://sass-lang.com/documentation/values/strings/">String</a>
    </dd>
    <dt>
        <code>$source</code>
    </dt>
    <dd>
        The source of the error, for additional context.
    </dd>
    <dd>
        <strong><i>Type</i>:</strong> <a target="_blank" href="https://sass-lang.com/documentation/values/strings/">String</a> | <code><a target="_blank" href="https://sass-lang.com/documentation/values/null/">null</a></code>
    </dd>
    <dd>
        <strong><i>Default</i>:</strong> <code>null</code>
    </dd>
    <dt>
        <code>$catch</code>
    </dt>
    <dd>
        Optionally catch errors and output them as CSS comments without stopping compilation.
    </dd>
    <dd>
        <strong><i>Type</i>:</strong> <a target="_blank" href="https://sass-lang.com/documentation/values/booleans/">Boolean</a> | <code>'warn'</code>
    </dd>
    <dd>
        <strong><i>Default</i>:</strong> <code>false</code>
    </dd>
</dl>

<h3>Output</h3>
<p>A message detailing the source and error, when <code>$catch</code> is <code>true</code>.</p>

<h3>Example</h3>
<details>
    <summary>View SCSS Code</summary>
    
```scss
@use '@sasses/throw';

$run: 5;
$total: 6;

@if ($run != $total) {
    @include throw.exception(
        $message: 'The results don’t add up.',
        $source: 'report',
        $catch: true
    );
}
```

</details>

<h2>Variable Mixin</h2>

```scss
throw.variable($message, $catch: false, $names...);
// or
variable-exception($message, $catch: false, $names...);
```

<p>Use in place of variable <code>@error</code> statements inside mixins or other control structures with CSS output (not functions).</p>
<p>When the <code>$catch</code> parameter is set, the function will output errors as comments without stopping compilation.</p>

<h3>Parameters</h3>
<dl>
    <dt>
        <code>$message</code>
    </dt>
    <dd>
        The error message to report.
    </dd>
    <dd>
        <strong><i>Type</i>:</strong> <a target="_blank" href="https://sass-lang.com/documentation/values/strings/">String</a>
    </dd>
    <dt>
        <code>$catch</code>
    </dt>
    <dd>
        Optionally catch errors and output them as CSS comments without stopping compilation.
    </dd>
    <dd>
        <strong><i>Type</i>:</strong> <a target="_blank" href="https://sass-lang.com/documentation/values/booleans/">Boolean</a> | <code>'warn'</code>
    </dd>
    <dd>
        <strong><i>Default</i>:</strong> <code>false</code>
    </dd>
    <dt>
        <code>$names</code>
    </dt>
    <dd>
        The names of the variables for which there is an issue.
    </dd>
    <dd>
        <strong><i>Type</i>:</strong> <a target="_blank" href="https://sass-lang.com/documentation/values/lists/#argument-lists">ArgList</a>
    </dd>
</dl>

<h3>Output</h3>
<p>A message detailing the variable source and error, when <code>$catch</code> is <code>true</code>.</p>

<h3>Example</h3>
<details>
    <summary>View SCSS Code</summary>
    
```scss
@use 'sass:meta';
@use '@sasses/throw';

$height: 20rem !default;

@if $height < 0 {
    @include throw.variable(
        'Value must not be less than zero, but is `#{$height}`',
        true,
        'height'
    );
}
```

</details>

<h2>Variable Type Mixin</h2>

```scss
throw.variable-type($name, $value, $catch: false, $types...);
// or
variable-type-exception($name, $value, $catch: false, $types...);
```

<p>Use in place of variable type <code>@error</code> statements inside mixins or other control structures with CSS output (not functions).</p>
<p>When the <code>$catch</code> parameter is set, the function will output errors as comments without stopping compilation.</p>

<h3>Parameters</h3>
<dl>
    <dt>
        <code>$name</code>
    </dt>
    <dd>
        The name of the variable which has received the wrong type.
    </dd>
    <dd>
        <strong><i>Type</i>:</strong> <a target="_blank" href="https://sass-lang.com/documentation/values/strings/">String</a>
    </dd>
    <dt>
        <code>$value</code>
    </dt>
    <dd>
        The value which was received.
    </dd>
    <dd>
        <strong><i>Type</i>:</strong> <a target="_blank" href="https://sass-lang.com/documentation/values/strings/">String</a>
    </dd>
    <dt>
        <code>$catch</code>
    </dt>
    <dd>
        Optionally catch errors and output them as CSS comments without stopping compilation.
    </dd>
    <dd>
        <strong><i>Type</i>:</strong> <a target="_blank" href="https://sass-lang.com/documentation/values/booleans/">Boolean</a> | <code>'warn'</code>
    </dd>
    <dd>
        <strong><i>Default</i>:</strong> <code>false</code>
    </dd>
    <dt>
        <code>$types</code>
    </dt>
    <dd>
        The types which are expected.
    </dd>
    <dd>
        <strong><i>Type</i>:</strong> <a target="_blank" href="https://sass-lang.com/documentation/values/lists/#argument-lists">ArgList</a>
    </dd>
</dl>

<h3>Output</h3>
<p>A message detailing the variable type source and error, when <code>$catch</code> is <code>true</code>.</p>

<h3>Example</h3>
<details>
    <summary>View SCSS Code</summary>
    
```scss
@use 'sass:meta';
@use '@sasses/throw';

$height: 20rem !default;

@if meta.type-of($height) != 'number' {
    @include throw.variable-type(
        'height',
        $height,
        false,
        'number'
    );
}
```

</details>

<h2>Parameter Mixin</h2>

```scss
throw.parameter($message, $context, $catch: false, $names...);
// or
parameter-exception($message, $context, $catch: false, $names...);
```

<p>Use in place of parameter <code>@error</code> statements inside mixins or other control structures with CSS output (not functions).</p>
<p>When the <code>$catch</code> parameter is set, the function will output errors as comments without stopping compilation.</p>

<h3>Parameters</h3>
<dl>
    <dt>
        <code>$message</code>
    </dt>
    <dd>
        The message which describes the issue.
    </dd>
    <dd>
        <strong><i>Type</i>:</strong> String
    </dd>
    <dt>
        <code>$context</code>
    </dt>
    <dd>
        The name of the function or mixin issuing the error.
    </dd>
    <dd>
        <strong><i>Type</i>:</strong> *
    </dd>
    <dt>
        <code>$catch</code>
    </dt>
    <dd>
        Optionally catch errors and output them as CSS comments without stopping compilation.
    </dd>
    <dd>
        <strong><i>Type</i>:</strong> <a target="_blank" href="https://sass-lang.com/documentation/values/booleans/">Boolean</a> | <code>'warn'</code>
    </dd>
    <dd>
        <strong><i>Default</i>:</strong> <code>false</code>
    </dd>
    <dt>
        <code>$names</code>
    </dt>
    <dd>
        The names of the parameters for which there is an issue.
    </dd>
    <dd>
        <strong><i>Type</i>:</strong> <a target="_blank" href="https://sass-lang.com/documentation/values/lists/#argument-lists">ArgList</a>
    </dd>
</dl>

<h3>Output</h3>
<p>A message detailing the parameter source and error, when <code>$catch</code> is <code>true</code>.</p>

<h3>Example</h3>
<details>
    <summary>View SCSS Code</summary>
    
```scss
@use 'sass:meta';
@use 'sass:list';
@use '@sasses/throw';

@mixin button($color, $variant){

    $variants: solid flat outline;

    @if meta.type-of($color) != 'color'{
        @include throw.parameter-type(
            'button', // context
            'color', // name
            $color, // value
            true, // catch
            'color' // types
        );
    }
    
    @if list.index($variants, $variant) == null {
        @include throw.parameter(
            'Must be "solid", "flat", or "outline".', // message
            'buton', // context
            true, // catch
            'variant', // names
        );
    }
    
    // ...
    // button code
    // ...
}
```

</details>

<h2>Parameter Type Mixin</h2>

```scss
throw.parameter-type($context, $name, $value, $catch: false, $types...);
// or
parameter-type-exception($context, $name, $value, $catch: false, $types...);
```

<p>Use in place of parameter <code>@error</code> statements inside mixins or other control structures with CSS output (not functions).</p>
<p>When the <code>$catch</code> parameter is set, the function will output errors as comments without stopping compilation.</p>

<h3>Parameters</h3>
<dl>
    <dt>
        <code>$context</code>
    </dt>
    <dd>
        The name of the function or mixin issuing the error.
    </dd>
    <dd>
        <strong><i>Type</i>:</strong> <a target="_blank" href="https://sass-lang.com/documentation/values/strings/">String</a>
    </dd>
    <dt>
        <code>$name</code>
    </dt>
    <dd>
        The name of the parameter which has received the wrong type.
    </dd>
    <dd>
        <strong><i>Type</i>:</strong> <a target="_blank" href="https://sass-lang.com/documentation/values/strings/">String</a>
    </dd>
    <dt>
        <code>$value</code>
    </dt>
    <dd>
        The value which was received.
    </dd>
    <dd>
        <strong><i>Type</i>:</strong> *
    </dd>
    <dt>
        <code>$catch</code>
    </dt>
    <dd>
        Optionally catch errors and output them as CSS comments without stopping compilation.
    </dd>
    <dd>
        <strong><i>Type</i>:</strong> <a target="_blank" href="https://sass-lang.com/documentation/values/booleans/">Boolean</a> | <code>'warn'</code>
    </dd>
    <dd>
        <strong><i>Default</i>:</strong> <code>false</code>
    </dd>
    <dt>
        <code>$types</code>
    </dt>
    <dd>
        The types which are expected.
    </dd>
    <dd>
        <strong><i>Type</i>:</strong> <a target="_blank" href="https://sass-lang.com/documentation/values/lists/#argument-lists">ArgList</a>
    </dd>
</dl>

<h3>Output</h3>
<p>A message detailing the parameter type source and error, when <code>$catch</code> is <code>true</code>.</p>

<h3>Example</h3>
<details>
    <summary>View SCSS Code</summary>
    
```scss
@use 'sass:meta';
@use 'sass:list';
@use '@sasses/throw';

@mixin button($color, $variant){

    $variants: solid flat outline;

    @if meta.type-of($color) != 'color'{
        @include throw.parameter-type(
            'button', // context
            'color', // name
            $color, // value
            true, // catch
            'color' // types
        );
    }
    
    @if list.index($variants, $variant) == null {
        @include throw.parameter(
            'Must be "solid", "flat", or "outline".', // message
            'buton', // context
            true, // catch
            'variant', // names
        );
    }
    
    // ...
    // button code
    // ...
}
```

</details>

<h1>Functions</h1>

<h2>Exception Function</h2>

```scss
throw.exception($message, $source: null, $catch: false);
// or
throw-exception($message, $source: null, $catch: false);
```

<p>Use in place of <code>@error</code> statements inside functions.</p>
<p>When the <code>$catch</code> parameter is set, the function will return errors without stopping compilation. </p>

<h3>Parameters</h3>
<dl>
    <dt>
        <code>$message</code>
    </dt>
    <dd>
        The error message to report.
    </dd>
    <dd>
        <strong><i>Type</i>:</strong> <a target="_blank" href="https://sass-lang.com/documentation/values/strings/">String</a>
    </dd>
    <dt>
        <code>$source</code>
    </dt>
    <dd>
        The source of the error, for additional context.
    </dd>
    <dd>
        <strong><i>Type</i>:</strong> <a target="_blank" href="https://sass-lang.com/documentation/values/strings/">String</a> | <code><a target="_blank" href="https://sass-lang.com/documentation/values/null/">null</a></code>
    </dd>
    <dd>
        <strong><i>Default</i>:</strong> <code>null</code>
    </dd>
    <dt>
        <code>$catch</code>
    </dt>
    <dd>
        Optionally catch errors and output them as CSS comments without stopping compilation.
    </dd>
    <dd>
        <strong><i>Type</i>:</strong> <a target="_blank" href="https://sass-lang.com/documentation/values/booleans/">Boolean</a> | <code>'warn'</code>
    </dd>
    <dd>
        <strong><i>Default</i>:</strong> <code>false</code>
    </dd>
</dl>

<h3>Return Value</h3>
<dl>
    <dt>
        <a target="_blank" href="https://sass-lang.com/documentation/values/strings/">String</a>
    </dt>
    <dd>
        A message detailing the source and error, when <code>$catch</code> is <code>true</code>.
    </dd>
</dl>

<h3>Example</h3>
<details>
    <summary>View SCSS Code</summary>
    
```scss
@use 'sass:meta';
@use '@sasses/throw';

@function add($a, $b) {
    @if (meta.type-of($a) != 'number') or (meta.type-of($b) != 'number') {
        @return throw.error(
            $message: '$a and $b must both be numbers',
            $source: 'add()',
            $catch: true
        );
    }
    @return $a + $b;
}
```

</details>

<h2>Variable Function</h2>

```scss
throw.variable($message, $catch: false, $names...);
// or
variable-exception($message, $catch: false, $names...);
```

<p>Returns an error message stating an issue with one or more variables.</p>

<h3>Parameters</h3>
<dl>
    <dt>
        <code>$message</code>
    </dt>
    <dd>
        The message which describes the issue.
    </dd>
    <dd>
        <strong><i>Type</i>:</strong> <a target="_blank" href="https://sass-lang.com/documentation/values/strings/">String</a>
    </dd>
    <dt>
        <code>$catch</code>
    </dt>
    <dd>
        Optionally catch errors and output them as CSS comments without stopping compilation.
    </dd>
    <dd>
        <strong><i>Type</i>:</strong> <a target="_blank" href="https://sass-lang.com/documentation/values/booleans/">Boolean</a> | <code>'warn'</code>
    </dd>
    <dd>
        <strong><i>Default</i>:</strong> <code>false</code>
    </dd>
    <dt>
        <code>$names</code>
    </dt>
    <dd>
        The names of the variables for which there is an issue.
    </dd>
    <dd>
        <strong><i>Type</i>:</strong> <a target="_blank" href="https://sass-lang.com/documentation/values/lists/#argument-lists">ArgList</a>
    </dd>
</dl>

<h3>Return Value</h3>
<dl>
    <dt>
        <a target="_blank" href="https://sass-lang.com/documentation/values/strings/">String</a>
    </dt>
    <dd>
        A message detailing the variable source and error, when <code>$catch</code> is <code>true</code>.
    </dd>
</dl>

<h3>Example</h3>
<details>
    <summary>View SCSS Code</summary>

```scss
@use 'sass:meta';
@use '@sasses/throw';

$height: 20rem !default;

@if $height < 0 {
    @error throw.variable(
        'Value must not be less than zero, but is `#{$height}`',
        true,
        'height'
    );
}
```

</details>

<h2>Variable Type Function</h2>

```scss
throw.variable-type($name, $value, $catch: false, $types...);
// or
variable-type-exception($name, $value, $catch: false, $types...);
```

<p>Returns an error message stating a variable received the wrong type.</p>

<h3>Parameters</h3>
<dl>
    <dt>
        <code>$name</code>
    </dt>
    <dd>
        The name of the variable which has received the wrong type.
    </dd>
    <dd>
        <strong><i>Type</i>:</strong> <a target="_blank" href="https://sass-lang.com/documentation/values/strings/">String</a>
    </dd>
    <dt>
        <code>$value</code>
    </dt>
    <dd>
        The value which was received.
    </dd>
    <dd>
        <strong><i>Type</i>:</strong> <a target="_blank" href="https://sass-lang.com/documentation/values/strings/">String</a>
    </dd>
    <dt>
        <code>$catch</code>
    </dt>
    <dd>
        Optionally catch errors and output them as CSS comments without stopping compilation.
    </dd>
    <dd>
        <strong><i>Type</i>:</strong> <a target="_blank" href="https://sass-lang.com/documentation/values/booleans/">Boolean</a> | <code>'warn'</code>
    </dd>
    <dd>
        <strong><i>Default</i>:</strong> <code>false</code>
    </dd>
    <dt>
        <code>$types</code>
    </dt>
    <dd>
        The types which are expected.
    </dd>
    <dd>
        <strong><i>Type</i>:</strong> <a target="_blank" href="https://sass-lang.com/documentation/values/lists/#argument-lists">ArgList</a>
    </dd>
</dl>

<h3>Return Value</h3>
<dl>
    <dt>
        <a target="_blank" href="https://sass-lang.com/documentation/values/strings/">String</a>
    </dt>
    <dd>
        A message detailing the variable type source and error, when <code>$catch</code> is <code>true</code>.
    </dd>
</dl>

<h3>Example</h3>
<details>
    <summary>View SCSS Code</summary>

```scss
@use 'sass:meta';
@use '@sasses/throw';

$height: 20rem !default;

@if meta.type-of($height) != 'number' {
    @error throw.variable-type(
        'height',
        $height,
        true,
        'number'
    );
}
```

</details>

<h2>Parameter Function</h2>

```scss
throw.parameter($message, $context, $catch: false, $names...);
// or
parameter-exception($message, $context, $catch: false, $names...);
```

<p>Returns an error message stating an issue with one or more parameters.</p>

<h3>Parameters</h3>
<dl>
    <dt>
        <code>$message</code>
    </dt>
    <dd>
        The message which describes the issue.
    </dd>
    <dd>
        <strong><i>Type</i>:</strong> String
    </dd>
    <dt>
        <code>$context</code>
    </dt>
    <dd>
        The name of the function or mixin issuing the error.
    </dd>
    <dd>
        <strong><i>Type</i>:</strong> *
    </dd>
    <dt>
        <code>$catch</code>
    </dt>
    <dd>
        Optionally catch errors and output them as CSS comments without stopping compilation.
    </dd>
    <dd>
        <strong><i>Type</i>:</strong> <a target="_blank" href="https://sass-lang.com/documentation/values/booleans/">Boolean</a> | <code>'warn'</code>
    </dd>
    <dd>
        <strong><i>Default</i>:</strong> <code>false</code>
    </dd>
    <dt>
        <code>$names</code>
    </dt>
    <dd>
        The names of the parameters for which there is an issue.
    </dd>
    <dd>
        <strong><i>Type</i>:</strong> <a target="_blank" href="https://sass-lang.com/documentation/values/lists/#argument-lists">ArgList</a>
    </dd>
</dl>

<h3>Return Value</h3>
<dl>
    <dt>
        <a target="_blank" href="https://sass-lang.com/documentation/values/strings/">String</a>
    </dt>
    <dd>
        A message detailing the parameter source and error, when <code>$catch</code> is <code>true</code>.
    </dd>
</dl>

<h3>Example</h3>
<details>
    <summary>View SCSS Code</summary>
    
```scss
@use 'sass:meta';
@use 'sass:list';
@use '@sasses/throw';

@function from($pairs...){
    @if list.length($pairs) < 1{
        @return throw.parameter(
            'One or more key/value pairs are required',
            'from',
            false,
            'pairs'
        );
    }
}
```

</details>

<h2>Parameter Type Function</h2>

```scss
throw.parameter-type($context, $name, $value, $catch: false, $types...);
// or
parameter-type-exception($context, $name, $value, $catch: false, $types...);
```

<p>Returns an error message stating a parameter received the wrong type.</p>

<h3>Parameters</h3>
<dl>
    <dt>
        <code>$context</code>
    </dt>
    <dd>
        The name of the function or mixin issuing the error.
    </dd>
    <dd>
        <strong><i>Type</i>:</strong> <a target="_blank" href="https://sass-lang.com/documentation/values/strings/">String</a>
    </dd>
    <dt>
        <code>$name</code>
    </dt>
    <dd>
        The name of the parameter which has received the wrong type.
    </dd>
    <dd>
        <strong><i>Type</i>:</strong> <a target="_blank" href="https://sass-lang.com/documentation/values/strings/">String</a>
    </dd>
    <dt>
        <code>$value</code>
    </dt>
    <dd>
        The value which was received.
    </dd>
    <dd>
        <strong><i>Type</i>:</strong> *
    </dd>
    <dt>
        <code>$catch</code>
    </dt>
    <dd>
        Optionally catch errors and output them as CSS comments without stopping compilation.
    </dd>
    <dd>
        <strong><i>Type</i>:</strong> <a target="_blank" href="https://sass-lang.com/documentation/values/booleans/">Boolean</a> | <code>'warn'</code>
    </dd>
    <dd>
        <strong><i>Default</i>:</strong> <code>false</code>
    </dd>
    <dt>
        <code>$types</code>
    </dt>
    <dd>
        The types which are expected.
    </dd>
    <dd>
        <strong><i>Type</i>:</strong> <a target="_blank" href="https://sass-lang.com/documentation/values/lists/#argument-lists">ArgList</a>
    </dd>
</dl>

<h3>Return Value</h3>
<dl>
    <dt>
        <a target="_blank" href="https://sass-lang.com/documentation/values/strings/">String</a>
    </dt>
    <dd>
        A message detailing the parameter type source and error, when <code>$catch</code> is <code>true</code>.
    </dd>
</dl>

<h3>Example</h3>
<details>
    <summary>View SCSS Code</summary>
    
```scss
@use 'sass:meta';
@use '@sasses/throw';

@function is-dark($color){
    @if meta.type-of($color) != 'color'{
        @return throw.parameter-type($context, $name, $value, $catch: false, $types...);
    }
}
```

</details>