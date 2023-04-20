Before running Plexorcist for the first time, you need to edit `plexorcist.config.json`. The default file looks like this:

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

If you're running Plexorcist on the same machine as the Plex Media Server than you can leave this as `localhost` or change it to the appropriate hostname.

## PLEX_PORT

The default port is `32400`, but you can change it according to your installation.

## PLEX_TOKEN

In the Plex web interface, open the page of any piece of media (this represents the last child of that media, whether it's a show or a movie). Next to the Edit button you should see three dots. Clicking on those should open a menu like in the bellow picture.

![Screenshot 2023-04-20 at 12 10 09 PM](https://user-images.githubusercontent.com/1278794/233318377-4bbb3e7d-5cb4-4120-a432-29befdc5ffed.png)

Click on `Get Info` and then in the modal that pops up, in the bottom left click on `View XML`. This will open the media metadata in the form of XML, in a new tab. From the URL of that tab you can extract the `X-Plex-Token` which coincidentally is the last parameter in the URL.

You can now replace `<your_plex_token_here>` with `X-Plex-Token` value.

## PLEX_LIBRARY

Same as before, open the Plex web interface. Open the library you want to use Plexorcist on, and from the url you can extract the library id. Find the `source` parameter and use it as your `PLEX_LIBRARY` value.