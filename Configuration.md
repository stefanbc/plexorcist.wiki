Before running Plexorcist for the first time, make sure this setting is enabled in your Plex installation. You can find it in `Settings/Library`.

![Screenshot 2023-04-20 at 12 25 26 PM](https://user-images.githubusercontent.com/1278794/233322472-37f2baa5-1a2f-4b5f-a16f-54dd7eb96109.png)

You will also need to edit `plexorcist.config.json`. The default file looks like this:

```json
{
    "PLEX_HOSTNAME": "localhost",
    "PLEX_PORT": 32400,
    "PLEX_TOKEN": "<your_plex_token_here>",
    "PLEX_LIBRARY": 0,
    "IFTTT_WEBHOOK": "<your_ifttt_webhook_url_here>",
    "WHITELIST": [
        "SERIES 1",
        "MOVIE 1"
    ],
    "I18N": {
        "WHITELISTED": "{} - {} is whitelisted!",
        "WATCHED_VIDES_REMOVED": "{} - {} watched videos were removed and {} GB reclaimed:",
        "NOTIFICATION": "{} - Notification sent!",
        "IFTTT_ERROR": "{} - IFTTT Webhook URL not set!",
        "NO_VIDEOS": "{} - No videos to delete!",
        "HTTPError": "HTTP error occurred: {}",
        "ConnectionError": "Error connecting: {}",
        "Timeout": "Timeout error occurred: {}",
        "RequestException": "An error occurred: {}"
    }
}
```

## PLEX_HOSTNAME

If you're running Plexorcist on the same machine as Plex than you can leave this as `localhost` or change it to the appropriate hostname.

## PLEX_PORT

The default port is `32400`, but you can change it according to your installation.

## PLEX_TOKEN

In the Plex web interface, open the page of any piece of media (this represents the last child of that media, whether it's a show or a movie). Next to the Edit button you should see three dots. Clicking on those should open a menu like bellow.

![Screenshot 2023-04-20 at 12 10 09 PM](https://user-images.githubusercontent.com/1278794/233318377-4bbb3e7d-5cb4-4120-a432-29befdc5ffed.png)

Click on `Get Info` and then in the modal that pops up, in the bottom left click on `View XML`. This will open the media metadata in the form of XML, in a new tab. From the URL of that tab you can extract the `X-Plex-Token` which coincidentally is the last parameter in the URL.

You can now replace `<your_plex_token_here>` with the `X-Plex-Token` value.

## PLEX_LIBRARY

Same as before, open the Plex web interface. Open the library you want to use Plexorcist on, and from the url you can extract the library id. Find the `source` parameter and use it as your `PLEX_LIBRARY` value.

## IFTTT_WEBHOOK

This is optional, so you don't have to add it. I wanted a way to get notified if the script ran and what items were deleted from Plex. You can find more info [here](https://ifttt.com/maker_webhooks).

A valid `IFTTT_WEBHOOK` would look something like this:

```
  https://maker.ifttt.com/trigger/<name_of_your_hook>/with/key/<key_generated_by_IFTTT>
```

## WHITELIST

You can add as many Movies or TV Shows you want in the whitelist and they will be ignored by Plexorcist.

## I18N

You can change the strings to another language or if you're feeling extra fancy use [these ones](https://github.com/stefanbc/Plexorcist/wiki/I18N---King-James-Version).

***

You can now run Plexorcist by following this [guide](https://github.com/stefanbc/Plexorcist/wiki/Running).