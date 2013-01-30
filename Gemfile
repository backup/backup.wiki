source "http://rubygems.org"

gem 'gollum',
    :git => 'git://github.com/burns/gollum.git',
    :branch => 'backup'

# When working with the wiki locally, Gollum will not show changes in the
# browser until your changes are commited. One way to deal with this is to
# create a "working" commit, by making some small change and committing it.
# Then, setup VIM to automatically amend that commit whenever you save a file.
#
# VIM autocmd to commit --amend on changes:
#
#   :autocmd BufWritePost *.md :execute ':silent !git commit --amend -C HEAD <afile>' | :normal <C-L>
#
# To see if the autocmd is set or not:
#
#   :autocmd BufWritePost *.md
#
# To remove the autocmd:
#
#   :autocmd! BufWritePost *.md
#
#
# Once all changes are complete, you can amend the commit's message,
# or even split it up (one per file changed), before pushing your changes.
#
# *** Just remember to check for upstream changes before doing so,
#     since the wiki may be edited via the web interface.
#
# Also note that the Home.md page links are hard-coded to the live wiki on github.
# So when browsing locally, use the links on the "All Pages" page.
