1. This tool should enable users to search through the path. Experience can be improved using fzf kind of search.
2. Configuration support is needed to search across different aws configurations.
3. Input - get the base path from which recursive search is made.
4. Currently using the command 

`alias ssm='aws ssm get-parameters-by-path --path /config/security-filter_dev/ --recursive --with-decryption | jq -r '\''.Parameters[] | "\(.Name) : \(.Value)"'\'' | fzf'` 

and this can be done using library

