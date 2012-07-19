django-usertools comes with a template tag library called `usertools`. You can include this template tag library in your templates with the following code:

```html
{% load usertools %}
```

This library contains the following template tags and filters:


## Filter: display_name

Returns a display name for the given user, defaulting to a fallback if the user does not specify a first name or a last name.

### Usage

```html
{{user|display_name}}
{{user|display_name:"Anonymous"}}
```