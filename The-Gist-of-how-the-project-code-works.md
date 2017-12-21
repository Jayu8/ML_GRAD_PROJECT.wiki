1. Cross-validated class probabilities (mode = cv)of the selected models are calculated and this is used to get the weights.
2. The predictions of the selected models are blended using
```
for i in range(len(pred_models)):
        result = result + pred_models[i] * x[i] 
    result /= sum(c)
``` 
3. Minimize the log-loss function using the Constrained Optimization BY Linear Approximation (COBYLA) method to get the weights.
[Scipy link](https://docs.scipy.org/doc/scipy/reference/generated/scipy.optimize.fmin_cobyla.html)
```
p = fmin_cobyla(logloss_blended_predictions, p0, args=(val_predictions, val_labels),\
    cons=[min(p)>0], rhoend=1e-5)
```
4. Ensembling, attach the weights to the prediction files obtained without cross validation (mode = submission) of each model and averaging the predictions to get the output.
```
for i, r in enumerate(readers[1:]):
                preds += weights[i+1] * np.array(map(float, r.next()[1:])) # all 9 product prob of diff algo
            preds /= np.sum(weights)
```

