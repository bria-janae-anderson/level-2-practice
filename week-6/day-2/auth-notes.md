# Week 6 Day 2 — Auth notes

Write 1–2 sentences for each, in your own words. **No keys in this file**: it gets pushed.

## API key

What is it for?

API key is a disclosed string that says, "this request came from my account". Anyone who copies, can use your account.

## OAuth

What is it for? (Think: "Sign in with Google" on another website.)

OAuth is for an app that uses another app for a user, without retrieving their password.

## JWT

What is it for? (Think: the wristband you get after showing your ID at the door.)

JWT is for after you log in. The server gives you a "signed token", that's showed with each request. That way, you don't log in every time it expires.

## Where did my key live today?

Which file, and why doesn't it get pushed?

Today, my key lived inside config.js. It doesn't get pushed because if it were, it would end up on GitHub for everyone to see. It wouldn't be a secret anymore.

## Could I put this page on GitHub Pages? Why not?

This page can be put on GitHub as long as the key isn't exposed.

