# TODOs

## Switch to using the simple parser written for the command in place of regex

This will allow me to capture foo_0001 easily, and it will be more performant. However, this is a bit of a rewrite, and I am more than a bit lazy. I *do* have the lexer and scanner done ( it was simple ).

##  Review what I am exporting from the lss package

I am certain that I have a large number of functions which I should make private. 

## Refactor to use goroutines and channels more extensively. 

Really, I am only using one channel in the transformation pipeline. I could be using a couple. Easily. And it might improve performance. I know that it would improve my understanding.

## Redo the code docs

I wrote them before understanding godoc. I wish that I had read up first, as they are *too* formatted. I could have been lazier. Which kills me.

## DirItem seems rather clumsy

I should have a DirRangeItem and a DirItem and create interfaces DirItemRangInter and DirItemInter. I think that this would be a useful refactoring in terms of learning Go better.

## Sorting Issue

I need to reintegrate the unsorted and sorted lists such that they are sorted in natural order, before presenting them. I am thinking about creating a new type:

    type RangePair struct {
         Name string  // eg foo.%04d.exr
         Range string // eg 1-3,5
         Spacing *int // the padding between name and range
    }

    func (rp RangePair) String() {
        return rp.Name + strings.Repeat(" ",rp.Spacing) + rp.Range
    }

    