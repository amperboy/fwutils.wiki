## Npm update / npm packages

In the same directory as your package.json file (usually requires sudo/linux or admin/windows):
*     npm install npm -g
*     npm update
*     npm outdated
*     npm run build

## Frontend project rebuild from scratch
In the same directory as your package.json file: frontend (usually requires sudo/linux or admin/windows). rm - Linux / Unix command, under windows use the appropriate commad or delete from windows explorer.

*     rm -rf node_modules 
*     rm package-lock.json
*     npm cache clean --force
*     npm install --verbose