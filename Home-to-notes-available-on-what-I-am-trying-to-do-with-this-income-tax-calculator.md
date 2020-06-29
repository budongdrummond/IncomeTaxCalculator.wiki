# Welcome to the IncomeTaxCalculator wiki!

## A basic programme (sort of, not basic at all for me) to calculate a user's income tax for Scottish tax rate for 2020 to 2021 tax year.

### What is needed prior to start the calculation, split into 3 options.

1. If the user know their pre-tax annual income.
2. If the user is paid on a 4 weekly basis but based on fix hours per week contract.
3. If the user is on zero-hour contract, i.e., on hourly basis paid job. No fixed hours nor contract.

### What else in consideration of income tax? its National Insurance contribution. This has not been implemented as yet.

National insurance would be deducted independently from any income tax calculation. It basically deduct a persons gross income with national insurance without the need of knowing anything else.

### So how the programme works?

Simply, the programme would ask the user with the 3 options. Any of the option selected would have their tax calculated the same way. the only differences are, how are the gross annual income is calculated based on how the income value is known.

Once the gross income or estimated gross income is determined, the programme would use the Scottish income tax banding to iterate through each tax bands. from each of the tax bands the taxable amount would then be added up together.

![Tax bands in Scottish budget](https://ichef.bbci.co.uk/news/amp/idt2/470/b4977a3d-d891-490c-8a2d-57bce5774f58?published=1581008324973)

After we have the, total taxable amount and national insurance contribution, we can deduct the gross annual income from it to get our net annual income. to estimate net monthly income, we then dived the net annual income by 12. We should be able to estimate the net monthly salary for the user.

### How accurate is it?

The calculation that is implemented in the programme is a text book tax calculator which can be found in online sources. Although saying that, the result should only be treated as estimation. The desired results should be within 5% tolerance level. Be mindful, the programme would only consider tax income and national insurance deductions and not include other things such as benefits nor pension contributions.

### Would other factors such as pension & benefits counted in the programme?

At the moment of creation, the answer to that is no. But, if time permitted, those factor can be added to the programme and should make the result even be more accurate (although it should still be treated as estimation).