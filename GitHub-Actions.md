As of Nov. 13 2019 GitHub Actions will no longer be completely free.

[Free accounts get 2000 minutes per month](https://github.com/features/actions).

Our builds average less than 20 minutes. That gives us a lower bound of 100 builds, which is likely more than we need.

It might still be keen to cache built dependencies whenever we can. We can likely drop it in half that way.