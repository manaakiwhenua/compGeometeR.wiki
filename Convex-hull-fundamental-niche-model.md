One common ecological application of a [convex hull](https://en.wikipedia.org/wiki/Convex_hull) is the modelling of the [fundamental niche](https://en.wikipedia.org/wiki/Ecological_niche#Hutchinsonian_niche) of a species.

Given 

[[images/temp-occ-global-map.png]]
[[images/rain-occ-global-map.png]]

[[images/fundamental-niche-env-space.png]]

[[images/fundamental-niche-geo-space.png]]

Putting the whole thing together produces the following script:

```R
#-------------------------------------------------------------------------------

# R version 3.5.3 (2019-03-11) -- "Great Truth"
# Platform: x86_64-w64-mingw32/x64 (64-bit)
library(compGeometeR) # version 1.0
library(raster) # version 2.9-5
library(rgbif) # version 1.3.0

#-------------------------------------------------------------------------------

# Download bioclimate data from WorldClim (https://www.worldclim.org/)
bioclim = getData('worldclim', var='bio', res=10)
mean_annual_temperature = bioclim[[1]] / 10 # divide by 10 to adjust units
total_annual_rainfall = bioclim[[12]]
plot(mean_annual_temperature, col=colorRampPalette(c("pink", "firebrick"))(10),
     main=expression(paste("Mean annual temperature (", degree, "C)")))
points(hedgehogCoords, pch=16, cex=0.5)
legend("bottomleft", legend=c("Hedgehog occurrence"), pch=16, bty="n", pt.cex=0.5)
plot(total_annual_rainfall, col=colorRampPalette(c("skyblue", "darkblue"))(10),
     main="Annual rainfall (mm)")
points(hedgehogCoords, pch=16, cex=0.5)
legend("bottomleft", legend=c("Hedgehog occurrence"), pch=16, bty="n", pt.cex=0.5)

#-------------------------------------------------------------------------------

# Download occurrence data from GBIF (https://www.gbif.org/)
hedgehog = occ_data(scientificName = "Erinaceus europaeus", hasCoordinate=TRUE)
hedgehogCoords = hedgehog$data[,c("decimalLongitude", "decimalLatitude")]
# Extract the climate data for each location
tempData = extract(mean_annual_temperature, hedgehogCoords)
rainData = extract(total_annual_rainfall, hedgehogCoords)
hedgehogData = cbind(hedgehogCoords, tempData, rainData)

#-------------------------------------------------------------------------------

# Create the fundamental niche as a convex hull
fundNiche = convex_hull(hedgehogData[,c("tempData", "rainData")])

# Plot the fundamental niche
plot(hedgehogData[,c("tempData", "rainData")], pch=16,
     xlim=c(0,20), ylim=c(0,3500),
     xlab=expression(paste("Mean annual temperature (", degree, "C)")), 
     ylab="Annual rainfall (mm)", las=1, bty="n",
     main="Hedgehog fundamental niche model in environmental space")
for (s in seq(nrow(fundNiche$hull_simplices))) {
  lines(fundNiche$input_points[fundNiche$hull_simplices[s, ], ], col = "red")
}
legend("topleft", legend=c("Hedgehog occurrence"), pch=16, bty="n")
legend("topright", legend=c("Fundamental niche"), col="red", lwd=1, bty="n")

#-------------------------------------------------------------------------------

# Determine which global climate values are within the fundamental niche
tempRasterValues = getValues(mean_annual_temperature)
rainRasterValues = getValues(total_annual_rainfall)
globalClimate = as.data.frame(cbind(tempRasterValues, rainRasterValues))
nicheValues = in_convex_hull(fundNiche, globalClimate)

# Create new global raster and apply niche values
globalNiche = mean_annual_temperature
values(globalNiche) = nicheValues
globalNiche = mask(globalNiche, mask=mean_annual_temperature)

# Plot prediction and occurrences
plot(globalNiche, col=colorRampPalette(c("grey", "red"))(2),
     main="Hedgehog fundamental niche model in geographic space")
points(hedgehogCoords, pch=16, cex=0.5)
legend("bottomleft", legend=c("Hedgehog occurrence"), pch=16, bty="n", pt.cex=0.5)

#-------------------------------------------------------------------------------
```