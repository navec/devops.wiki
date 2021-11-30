``` sh
#!bin/bash
alias jq=./jq-win64.exe
API_KEY=AIzaSyBMOHubYcdXik9yrhX5f8b_FiR8XRCUG6U
INPUT=file.csv
OLDIFS=$IFS
IFS=';'
[ ! -f $INPUT ] && { echo "$INPUT file not found"; exit 99; }
INDEX=0
while read startCity startPostalCode startCountry endCity endPostalCode endCountry tonnes com
do
    if [[ $startCity &&  $INDEX != 0 ]]
        then
            ORIGIN="$startCity%2C$startPostalCode%2C$startCountry"
            DEST="$endCity%2C$endPostalCode%2C$endCountry"
            PARAMS="origins=$ORIGIN&destinations=$DEST&key=$API_KEY"
            URL="https://maps.googleapis.com/maps/api/distancematrix/json?$PARAMS"
            FORMATTED_URL=${URL// /%20}
            RESPONSE=$(curl -L -X GET ${FORMATTED_URL})
            DISTANCE=`echo "$RESPONSE" | jq -r '.rows[0].elements[0].distance.text'`
            echo "$startCity; $startPostalCode; $startCountry; $endCity; $endPostalCode; $endCountry; $DISTANCE; $tonnes; $com" >> log.csv
    else
        if [ $startCity ]
            then
                DISTANCE="Distance"
                echo "$startCity; $startPostalCode; $startCountry; $endCity; $endPostalCode; $endCountry; $DISTANCE; $tonnes; $com" >> log.csv
        fi
    fi
    ((INDEX=INDEX+1))
    
#curl -L -X GET
done < $INPUT
IFS=$OLDIFS

```