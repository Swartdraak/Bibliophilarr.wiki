# Supported integrations

Bibliophilarr integrates with indexers, download clients, import lists and notification services. The provider picker for the relevant settings screen shows the options shipped with your version.

<a name="filelist"></a>
<a name="gazelle"></a>
<a name="iptorrents"></a>
<a name="newznab"></a>
<a name="nyaa"></a>
<a name="torrentleech"></a>
<a name="torrentrssindexer"></a>
<a name="torznab"></a>

## Indexers

In Settings → Indexers, configure the source and choose the search modes it should support. Test the connection and verify that the source returns book categories. See System → Wiki → Indexers.

<a name="aria2"></a>
<a name="deluge"></a>
<a name="flood"></a>
<a name="hadouken"></a>
<a name="nzbget"></a>
<a name="nzbvortex"></a>
<a name="pneumatic"></a>
<a name="qbittorrent"></a>
<a name="rtorrent"></a>
<a name="sabnzbd"></a>
<a name="torrentblackhole"></a>
<a name="torrentdownloadstation"></a>
<a name="transmission"></a>
<a name="usenetblackhole"></a>
<a name="usenetdownloadstation"></a>
<a name="utorrent"></a>
<a name="vuze"></a>

## Download clients

In Settings → Download Clients, set up the connection and use a category dedicated to Bibliophilarr. Test access, then check that Bibliophilarr can read the completed-download path. See System → Wiki → Download Clients.

<a name="bibliophilarrimport"></a>
<a name="lazylibrarianimport"></a>

## Import lists

In Settings → Import Lists, choose a source, a destination root folder and the profiles for new entries. Test the connection before enabling automatic additions. See System → Wiki → Library Management.

<a name="apprise"></a>
<a name="customscript"></a>
<a name="discord"></a>
<a name="email"></a>
<a name="gotify"></a>
<a name="join"></a>
<a name="kavita"></a>
<a name="mailgun"></a>
<a name="notifiarr"></a>
<a name="ntfy"></a>
<a name="plexserver"></a>
<a name="prowl"></a>
<a name="pushbullet"></a>
<a name="pushover"></a>
<a name="sendgrid"></a>
<a name="signal"></a>
<a name="simplepush"></a>
<a name="slack"></a>
<a name="subsonic"></a>
<a name="synologyindexer"></a>
<a name="telegram"></a>
<a name="twitter"></a>
<a name="webhook"></a>

## Notifications

In Settings → Connect, select a provider and the events it should receive. Test the connection to verify delivery. See System → Wiki → Notifications.

## Troubleshooting

If a Test fails, check the address, credentials and connectivity from the machine or container that runs Bibliophilarr. [Collect diagnostic logs](https://github.com/Swartdraak/Bibliophilarr/blob/main/QUICKSTART.md#logging-and-diagnostics).
