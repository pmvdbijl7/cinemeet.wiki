To determine which templating engine I will use within my project, I have researched 3 known templating engines and have chosen the one with which I think I can work best. I made this choice based on previous experiences with other programming languages and the syntax of the templating engine. 

## Handlebars
Handlebars is a templating engine that uses curly brackets as an expression. A handlebars expression is a `{{`, some contents, followed by a `}}`. When the template is executed, these expressions are replaced with values from an input object.
For example:
```html
    <p>{{ firstname }} {{ lastname }}</p>
```
ForEach statements are done with Handlebars as follows:
```html
    <ul class="people_list">
        {{#each people}}
            <li>{{this}}</li>
        {{/each}}
    </ul>
```

## Pug
Pug is a templating engine that uses a hashtag and curly brackets as an expression. When I saw this syntax I found it very unclear to work with it. I prefer that you start an expression with the same tags you ended, this makes it easier for me to remember. Besides that, Pug does not looks like standard html at all, which I would rather not to have.   
An example of Pug syntax:
```pug
    p #{name}'s Pug source code!
```

## Embedded Javascript Templating (EJS)
EJS is a simple templating language that lets you generate HTML markup with plain JavaScript. It has a very simple syntax which is easy to use and easy to remember. Besides that, it is also very nice that they use plain JavaScript, because therefore you could, for example, just use your if statements as you always do, but within the html.   
The EJS syntax looks like this:
```html
    <p><%= user.firstname %> <%= user.lastname %></p>
```
And an if statement looks like this:
```html
    <% if (user) { %>
        <h2><%= user.name %></h2>
    <% } %>
```

# Chosen Templating Engine: EJS
I have chosen to use Embedded JavaScript Templating as a template engine, because I think it is a big advantage that you can use plain JavaScript in your html code. I also like that the start and end tags are easy to use and remember.