# Our Team Wall

A tiny practice project for our GitHub workshop. Everyone adds their own card, and together we build one page.

## Your task

Your facilitator gives you a **slot number**. You add your own card in that slot in `index.html`.

### Do it through Claude (recommended)

Tell Claude, one step at a time:

1. `Create a branch called <your-name>`
2. `What branch am I on?`  (you should see your name, not main)
3. `In index.html, replace the SLOT <your-number> comment with a card for me: emoji <pick one>, name <your name>, role <your role>`
4. `What did I change?`
5. `Commit my changes`
6. `Push my changes`
7. `Open a pull request`

That is the whole loop: branch -> change -> commit -> push -> pull request.

## The card pattern

Your card looks like this (Claude adds it for you):

```html
    <article class="card">
      <div class="emoji">🐱</div>
      <h2>Your Name</h2>
      <p>Your role</p>
    </article>
```

## See the result

Open `index.html` in a browser. After everyone's pull request is merged, the wall has all of us on it.
