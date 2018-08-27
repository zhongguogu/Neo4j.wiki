Installing Neo4j
First we’ll add the repository key to our keychain.

'''
wget --no-check-certificate -O - https://debian.neo4j.org/neotechnology.gpg.key | sudo apt-key add -
'''
Then add the repository to the list of apt sources.

'''
echo 'deb http://debian.neo4j.org/repo stable/' | sudo tee /etc/apt/sources.list.d/neo4j.list
'''

Finally update the repository information and install Neo4j.
'''
sudo apt update
120 packages can be upgraded. Run 'apt list --upgradable' to see them.
'''
'''
sudo apt install neo4j
'''
The server should have started automatically and should also be restarted at boot. If necessary the server can be stopped with '''sudo service neo4j stop'''
and restarted with '''sudo service neo4j start'''