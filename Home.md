

https://guekka.github.io/nixos-server-1/ for passwords 
look at mutable users



```
xdg.userDirs={
    enable=true;
    createDirectories=true;
    desktop="${config.home.homeDirectory}/desktop";
    documents="${config.home.homeDirectory}/documents";
    download="${config.home.homeDirectory}/downloads";
    music="${config.home.homeDirectory}/media/music";
    pictures="${config.home.homeDirectory}/media/pictures";
    publicShare="${config.home.homeDirectory}/share";
    templates="${config.home.homeDirectory}/templates";
    videos="${config.home.homeDirectory}/media/videos";
  };
```