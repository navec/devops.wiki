``` sh
#!bin/bash

# Read JSON 
alias jq=/path-for-windows/jq-win64.exe

# GOOGLE_MAP_KEY_PAI
API_KEY=

# Origine file
INPUT=/path/my-file.csv

# Separator
OLDIFS=$IFS
IFS=';'

# Check if file exist
[ ! -f $INPUT ] && { echo "$INPUT file not found"; exit 99; }

# Read csv file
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

            # Write to csv file
            echo "$startCity; $startPostalCode; $startCountry; $endCity; $endPostalCode; $endCountry; $DISTANCE; $tonnes; $com" >> log.csv
    else
        if [ $startCity ]
            then
                DISTANCE="Distance"
                # Write to csv file
                echo "$startCity; $startPostalCode; $startCountry; $endCity; $endPostalCode; $endCountry; $DISTANCE; $tonnes; $com" >> log.csv
        fi
    fi
    ((INDEX=INDEX+1))
    
#curl -L -X GET
done < $INPUT
IFS=$OLDIFS

```