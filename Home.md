# Welcome to the IncomeTaxCalculator wiki!

This is my very first console application written in C#. I have included the principle of inheritance, although, not all main pillars of inheritance has been applied. Although this is a basic programme, I feel its quite a challenging one to start with but this is what I have got so far.

The main functionality in this programme is to calculate person's income tax for Scottish tax rate for 2020 to 2021 tax year.

### What is needed prior to start the calculation, split into 3 options.

1. If the user know their pre-tax annual income.
2. If the user is paid on a 4 weekly basis but based on fix hours per week contract.
3. If the user is on zero-hour contract, i.e., on hourly basis paid job. No fixed hours nor contract.

### What other thing is considerate as income tax? Answer is National Insurance contribution. This has not been implemented for now (29/06/20).

**National insurance would be deducted independently from any income tax calculation**. It basically deduct a persons gross income with national insurance without the need of knowing anything else.

### So how the programme works?

Simply, the programme would ask the user with the 3 options. Any of the option selected would have their tax calculated the same way. the only differences are, how are the gross annual income is calculated based on how the income value is known.

Once the gross income or estimated gross income is determined, the programme would use the Scottish income tax banding to iterate through each tax bands. from each of the tax bands the taxable amount would then be added up together.

![Tax bands in Scottish budget](https://ichef.bbci.co.uk/news/amp/idt2/470/b4977a3d-d891-490c-8a2d-57bce5774f58?published=1581008324973)

After we have the, total taxable amount and national insurance contribution, we can deduct the gross annual income from it to get our net annual income. to estimate net monthly income, we then dived the net annual income by 12. We should be able to estimate the net monthly salary for the user.

### How accurate is it?

The calculation that is implemented in the programme is a text book tax calculator which can be found in online sources. Although saying that, **the result should only be treated as estimation**. The desired results should be within 5% tolerance level. **Be mindful, the programme would only consider tax income and national insurance deductions and not include other things such as benefits nor pension contributions**.

### Would other factors such as pension & benefits counted in the programme?

At the moment of creation, the answer to that is no. But, if time permitted, those factor can be added to the programme and should make the result even be more accurate (although it should still be treated as estimation).

### how do you calculate the income tax?

I will try to be as simple as possible using the example below;

let's _**assume users gross annual income is £30,000**_. This means the person's income are taxable across 3 different tax bands (technically 4 but the first tax bands are 0% and is a free personal allowance). If you look at the tax rates in the image above...

**_He/She would be taxed at 0%, 19%, 20% and 21%. to calculate this we would need to do the following_**;

1. from the known annual income of £30,000 we will need to deduct £12,500 for the personal allowance (the person would take home this amount tax-free).

2. With the deduction, we have a left-over of £17,500. Which we then use to calculate the next tax band (19%). To do this, we need to know maximum taxable amount for this tax band (the difference between the maximum & minimum thresholds on 19% starter rate tax band). E.g.,. max threshold for starter rate is £14,585 & min threshold for starter rate is £12,501. Therefore, the difference is £2,084 (this is the taxable amount for the starter rate) which taxed at 19% and gives us £395,96.

3. We continue to the next tax band (20%). Conduct the previous left-over salary ($17,500) minus taxable amount of the previous tax band (£2,084). Once we have the figure (£15,416) we can continue with the calculation for basic tax rate (20%) using the same formulae in the point 2 above.

4. Whenever the left-over salary is no longer larger then the next tax band rate thresholds differences (in this example, our remaining salary is at $4,843 and the differences between the maximum & minimum thresholds on 20% starter rate tax band is £10,573) we cannot go on to the next tax band. Instead with the remaining left-over we would calculate the the next tax band by multiplying the left-over by the next tax rate (21%)

5. We add-up all of the tax calculated in each bands.

6. Then minus the gross annual salary with the total tax amount to get net annual salary.

7. For the national insurance calculation takes place in different part but the principle is the same.