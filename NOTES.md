Reflection

# Lab 13.1 Reflection

## 1. Why whitelist IPs? What's risky about 0.0.0.0/0?

The IP list is basically a guest list. Only those addresses can even try to log in.
0.0.0.0/0 lets the whole internet try, so the password is the only thing standing
between strangers and your data. Fine for a lab, not for a real app. I also dropped
my db user from admin to just read/write, so a leaked password can't do as much damage.

## 2. What's dotenv for? Other ways to handle env variables?

dotenv loads my .env file into process.env, so my password never shows up in my code.
And since .env is in .gitignore, it never ends up on GitHub. In production you'd
usually paste them into your host's settings page (like Render or Heroku) or use
a secrets manager from AWS, Azure, or Google.

## 3. Couldn't connect? First things to check:

- Read the error. "bad auth" means the password, "timed out" means the network.
- Check the variable name matches .env exactly. (I typed MONGO_URO instead of MONGO_URI and got undefined.)
- Make sure <db_password> got swapped for the real password.
- Check Atlas: right user, IP allowed, cluster active.
