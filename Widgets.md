![Widgets](http://itsalec.co.uk/images/placid_dashboard.jpg)

You can set widgets to your dashboard based on requests you have set up in Placid, to get this to work properly it does require you to create some extra templates, but this means you get even greater flexibility.

Creating a widget is a `3` step process.

1. Create the directory `_widgets/placid` in your templates folder
2. Create a file with a name you can easily refer to i.e `twitterFeed.html`

Within this template you will have access to a variable `{{ response }}` which will be whatever is the response from the api. For example in the `twitterFeed` example, my template looks like this:

```twig
<table class="data fullwidth">
	<tbody>
		{% for tweet in response %}
		<tr>
			<td>
				<span class="light">{{ tweet.created_at|date('dS M Y') }}</span><br>
				{{ tweet.text }}
			</td>
		</tr>
		{% endfor %}
	</tbody>
</table>
```

3. Add a new widget and select `Placid request` from the type dropdown, you will be presented with `3` options.

**Colspan**  
This is how many columns you want the widget to span, default is 1

**Request**  
Select the request you want to get the response from, at the moment you can't add config on the fly, I'm not really sure if it's possible on a template level but maybe something for the future...so right now it will just take the request as it is set up in the template. So if you need something more refined it might be worth duplicating the request specifically for the widget.

Whatever the name of the request is, will be the heading for the widget.

**Template**   
Select the template you wish to display in your widget panel. 

Then save the widget and it will appear in your dashboard
