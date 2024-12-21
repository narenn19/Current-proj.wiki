# # Welcome to the Current-proj wiki!
 - name: Check PR title
        run: |
          title="${{ github.event.pull_request.title }}"
          if [[ $title =~ ^octocat ]]; then
          echo "PR title starts with ''"
          exit 0
          else
          echo "PR title did not start with ''"
          exit 1
          fi