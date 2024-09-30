# WIP
  * joining unaligned measurements or measurement-windows currently leads to the windows being cut with each other - but the values can not be combined. This should be solved by cutting the windows, but making all concurrent valid values accessible for expr. This also has the prerequisite of windows having an end-timestamp.

# open issues / known bugs
  * insertion of values that are older than a previously inserted point or at the exactly same time leads to defect caches (e.g. in case of pv forecasts that are updated repeatedly
  * json-values - how to evaluate (maybe preevaluate already on insert?); 
    * those may take a lot of space e.g. in the case of a V2 Goe-Charger. 
    * And currently can not be evaluated.

# backlog
  * upsert (e.g. to use especially for forecasts)
  * "compression" for measurements that change rarely, but are reported often (e.g. running sum of pv-generation. Typically does not change at night but my be reported continuously every like 10s)
