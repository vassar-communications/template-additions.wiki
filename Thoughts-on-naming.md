We haven't, so far, adopted CSS naming standards beyond BEM. All the components in this system use BEM, but there are some areas that we haven't really developed conventions for yet. I've found the following naming standards to be useful.


## Element naming

### Utility classes

While elements—modules, components, etc—use the BEM naming system, I've adopted a different format for utility classes. BEM is primarily for structural classes: classes that convey a particular module's hierarchy (`module__title`, `mediaCard--highlighted`).

Utility classes modify how an element looks/behaves: they apply a particular background, change the font-size, or float an element to the left or right. They aren't structural; ideally, they'd be as generic as possible, applicable to any module.

I've found it avoids confusion to use hyphens and underscores only as indicators of a particular structure, and write utility classes in a syntax similar to CSS property-value pairs:

* `theme:charcoal`
* `fontSize:large`
* `borderStyle:wireframe`

This avoids any chance that a module might be misread as being of a "charcoal" type, being a child of a non-existent parent called "borderStyle", etc. The colon is an immediate sign that this is a utility class, and also implies that there are, say, more themes in addition to the one specified here. I've noticed that the [Tailwind framework](https://tailwindcss.com/) takes a similar approach.

Colons can be used in class names if they're preceded by an escaping \ character:

```
.theme\:red {
	background: #f00;
}

```

### Sass variables

#### Multi-word names should be camelCase, not hyphenated 
	
In some frameworks, like Bootstrap, hyphens are used both for attributes of
an element (card-small, font-large-bold) and just for separating different 
words (font-sans-serif, dialog-box-medium). This can be a little confusing to read,
especially if the placement of words is significant. If your naming scheme follows
a pattern like [property]-[value]-[modifier], having two hyphenated words for one
of those values throws off the pattern.

Rather than using spaces in words, I think multi-word names should be formatted
in camelCase: font-sansSerif, dialogBox-medium. That way, the names are still clear,
but the structure isn't distracting.
	
	
#### Colors

Colors should use the following pattern: *[color]-[variant]--[usedFor]*

-	Color: Self-explanatory

-	Variant (optional): Indicates if this is a lighter or darker version of
	the main color. To indicate a very dark or light shade, use
	x's: xlight, xxdark.

-	usedFor (optional): Indicates if this specific shade is intended for a
	particular use. For a color like cream, you might have the main shade of cream
	and then a very slightly darker shade for use on borders. Indicating the purpose
	of the second shade answers the question of why you'd have two very similar
	shades of the same color.
	
	Note that usedFor is followed by double dashes. This is a BEM thing: implies
	that the color is a modifier of a different color. 






