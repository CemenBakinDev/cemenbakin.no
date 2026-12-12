# cemenbakin.no

The portfolio moved to **https://alexanderfomin.no** on 2026-12-12. This
repository only holds the old domain, because a GitHub Pages custom domain
belongs to exactly one repository.

Every file here sends the visitor to the same path, query and `#fragment` on
alexanderfomin.no: a script does it at once, and a meta refresh does it for
browsers without JavaScript. The four known page names exist as real files so
they answer 200 with a redirect; anything else lands on `404.html`, which does
the same. The site itself lives in `CemenBakinDev/CemenBakinDev.github.io`.
