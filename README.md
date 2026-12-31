# TRACE

A website for the fans of Beşiktaş, Fenerbahçe and Galatasaray. Matches on the front page, and for each club its squad, fixtures and transfers.

<p align="center">
  <img src="docs/home.png" alt="TRACE front page with Süper Lig and European matches" width="860">
</p>

- Vote for who will win, right in the match list
- Results with the winner in green and the loser in red, and a star to save the matches you care about
- A news ticker and football quotes that change by themselves
- A page to send your suggestions, saved to MySQL

| Squad | Fixtures |
|:---:|:---:|
| <img src="docs/squad.png" alt="Galatasaray squad table"> | <img src="docs/fixture.png" alt="Beşiktaş fixtures with coloured results"> |

There is a [video tour on YouTube](https://www.youtube.com/watch?v=M8aKtT4ygtc) and an introduction video in the repo, `websiteintroduction.mp4`.

## Run it

```bash
git clone https://github.com/enwsbayar/football-app.git
cd football-app
```

Open `index.html`. Everything except the suggestion form works without a server.

For the form you need PHP and MySQL, for example XAMPP: put the folder in `htdocs` and open it from http://localhost. `suggest.php` makes the database on the first message.

The site is in Turkish. The matches, squads and transfers are typed in by hand for the 2024/25 season, they do not update.
