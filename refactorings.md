moved rowbuilder back into testing package

grid
-----
package tictactoe.grid;

import tictactoe.Symbol;

import static tictactoe.Symbol.VACANT;
import static tictactoe.grid.RowGenerator.aRowGenerator;

/**
 * Created by Georgina on 16/05/2015.
 */
public class Grid {
    public static final int NUMBER_OF_CELLS_IN_ROW = 3;
    public static final int TOTAL_CELLS = NUMBER_OF_CELLS_IN_ROW * NUMBER_OF_CELLS_IN_ROW;
    public static final int BOTTOM_ROW_OFFSET = NUMBER_OF_CELLS_IN_ROW * 2;
    private static final int LEFT_CELL_INDEX = 0;
    private static final int MIDDLE_CELL_INDEX = 1;
    private static final int RIGHT_CELL_INDEX = 2;

    private Row topRow;
    private Row middleRow;
    private Row bottomRow;

    public Grid(Row topRow, Row middleRow, Row bottomRow) {
        this.topRow = topRow;
        this.middleRow = middleRow;
        this.bottomRow = bottomRow;
    }

    public boolean isEmptyAt(int index) {
        Row row = determineRowFrom(index);
        return isVacantAt(row, index);
    }

    public boolean containsWinningRow() {
        return winningHorizontalRow() ||
                winningVerticalColumn() ||
                winningDiagonal();
    }

    public Symbol getWinningSymbol() {
        return null;
    }

    public Grid update(int index, Symbol symbol) {
        return null;
    }

    private boolean winningDiagonal() {
        return generateLeftDiagonal().isWinningRow()
                || generateRightDiagonal().isWinningRow();
    }

    private Row generateRightDiagonal() {
        return aRowGenerator().withRightDiagonal(
                topRow.getSymbolAt(RIGHT_CELL_INDEX),
                middleRow.getSymbolAt(MIDDLE_CELL_INDEX),
                bottomRow.getSymbolAt(LEFT_CELL_INDEX)).generate();
    }

    private Row generateLeftDiagonal() {
        return aRowGenerator().withLeftDiagonal(
                topRow.getSymbolAt(LEFT_CELL_INDEX),
                middleRow.getSymbolAt(MIDDLE_CELL_INDEX),
                bottomRow.getSymbolAt(RIGHT_CELL_INDEX)).generate();
    }

    private Row generateVerticalRow(int startingOffset) {
        return aRowGenerator().withVerticalRow(
                topRow.getSymbolAt(startingOffset),
                middleRow.getSymbolAt(startingOffset),
                bottomRow.getSymbolAt(startingOffset), startingOffset).generate();

    }

    private boolean winningVerticalColumn() {
        return generateVerticalRow(LEFT_CELL_INDEX).isWinningRow()
                || generateVerticalRow(MIDDLE_CELL_INDEX).isWinningRow()
                || generateVerticalRow(RIGHT_CELL_INDEX).isWinningRow();
    }

    private boolean winningHorizontalRow() {
        return topRow.isWinningRow()
                || middleRow.isWinningRow()
                || bottomRow.isWinningRow();
    }

    private boolean isVacantAt(Row row, int index) {
        Cell[] cells = row.getCells();
        for (Cell cell : cells) {
            if (cell.getOffset() == index) {
                return cell.getSymbol() == VACANT;
            }
        }

        return false;
    }

    private Row determineRowFrom(int index) {
        if (index < NUMBER_OF_CELLS_IN_ROW) {
            return topRow;
        }
        if (index <= BOTTOM_ROW_OFFSET - 1) {
            return middleRow;
        }
        return bottomRow;
    }
}


GridContainsWinningRowTest
----------------------------
package tictactoe.grid;

import org.junit.Test;
import org.junit.runner.RunWith;
import org.junit.runners.Parameterized;

import java.util.Arrays;
import java.util.Collection;

import static org.hamcrest.MatcherAssert.assertThat;
import static org.hamcrest.Matchers.is;
import static tictactoe.Symbol.O;
import static tictactoe.Symbol.VACANT;
import static tictactoe.Symbol.X;
import static tictactoe.grid.Grid.BOTTOM_ROW_OFFSET;
import static tictactoe.grid.Grid.NUMBER_OF_CELLS_IN_ROW;
import static tictactoe.grid.RowBuilder.aRowBuilder;

/**
 * Created by Georgina on 17/05/2015.
 */
@RunWith(Parameterized.class)
public class GridContainsWinningRowTest {
    private static final int NO_OFFSET = 0;
    private final Row topRow;
    private final Row bottomRow;
    private final Row middleRow;
    private final boolean hasWinningRow;

    public GridContainsWinningRowTest(Row top, Row middle, Row bottom, boolean hasWinningRow) {
        this.topRow = top;
        this.middleRow = middle;
        this.bottomRow = bottom;
        this.hasWinningRow = hasWinningRow;
    }

    @Parameterized.Parameters
    public static Collection dataSetup() {
        return Arrays.asList(new Object[][]{
                {
                        aRowBuilder().withHorizontalRow(VACANT, VACANT, VACANT, NO_OFFSET).build(),
                        aRowBuilder().withHorizontalRow(VACANT, VACANT, VACANT, NUMBER_OF_CELLS_IN_ROW).build(),
                        aRowBuilder().withHorizontalRow(VACANT, VACANT, VACANT, BOTTOM_ROW_OFFSET).build(),
                        false
                },
                {
                        aRowBuilder().withHorizontalRow(X, X, X, NO_OFFSET).build(),
                        aRowBuilder().withHorizontalRow(VACANT, VACANT, VACANT, NUMBER_OF_CELLS_IN_ROW).build(),
                        aRowBuilder().withHorizontalRow(VACANT, VACANT, VACANT, BOTTOM_ROW_OFFSET).build(),
                        true
                },

                {
                        aRowBuilder().withHorizontalRow(VACANT, VACANT, VACANT, NO_OFFSET).build(),
                        aRowBuilder().withHorizontalRow(O, O, O, NUMBER_OF_CELLS_IN_ROW).build(),
                        aRowBuilder().withHorizontalRow(VACANT, VACANT, VACANT, BOTTOM_ROW_OFFSET).build(),
                        true
                },

                {
                        aRowBuilder().withHorizontalRow(VACANT, VACANT, VACANT, NO_OFFSET).build(),
                        aRowBuilder().withHorizontalRow(VACANT, VACANT, VACANT, NUMBER_OF_CELLS_IN_ROW).build(),
                        aRowBuilder().withHorizontalRow(X, X, X, BOTTOM_ROW_OFFSET).build(),
                        true
                },
                {
                        aRowBuilder().withHorizontalRow(X, VACANT, VACANT, NO_OFFSET).build(),
                        aRowBuilder().withHorizontalRow(X, VACANT, VACANT, NUMBER_OF_CELLS_IN_ROW).build(),
                        aRowBuilder().withHorizontalRow(X, VACANT, VACANT, BOTTOM_ROW_OFFSET).build(),
                        true
                },
                {
                        aRowBuilder().withHorizontalRow(VACANT, X, VACANT, NO_OFFSET).build(),
                        aRowBuilder().withHorizontalRow(VACANT, X, VACANT, NUMBER_OF_CELLS_IN_ROW).build(),
                        aRowBuilder().withHorizontalRow(VACANT, X, VACANT, BOTTOM_ROW_OFFSET).build(),
                        true
                },
                {
                        aRowBuilder().withHorizontalRow(VACANT, VACANT, X, NO_OFFSET).build(),
                        aRowBuilder().withHorizontalRow(VACANT, VACANT, X, NUMBER_OF_CELLS_IN_ROW).build(),
                        aRowBuilder().withHorizontalRow(VACANT, VACANT, X, BOTTOM_ROW_OFFSET).build(),
                        true
                },
                {
                        aRowBuilder().withHorizontalRow(X, VACANT, VACANT, NO_OFFSET).build(),
                        aRowBuilder().withHorizontalRow(VACANT, X, VACANT, NUMBER_OF_CELLS_IN_ROW).build(),
                        aRowBuilder().withHorizontalRow(VACANT, VACANT, X, BOTTOM_ROW_OFFSET).build(),
                        true
                },
                {
                        aRowBuilder().withHorizontalRow(VACANT, VACANT, X, 0).build(),
                        aRowBuilder().withHorizontalRow(VACANT, X, VACANT, NUMBER_OF_CELLS_IN_ROW).build(),
                        aRowBuilder().withHorizontalRow(X, VACANT, VACANT, BOTTOM_ROW_OFFSET).build(),
                        true
                }
        });
    }

    @Test
    public void identifiesWhenAWinningRowExistsInTheGrid() {
        Grid grid = new Grid(
                topRow,
                middleRow,
                bottomRow);

        assertThat(grid.containsWinningRow(), is(hasWinningRow));
    }
}

GridHasFreeCellAtIndexTest
----------------------------
package tictactoe.grid;

import org.junit.Test;
import org.junit.runner.RunWith;
import org.junit.runners.Parameterized;

import java.util.Arrays;
import java.util.Collection;

import static org.hamcrest.MatcherAssert.assertThat;
import static org.hamcrest.Matchers.is;
import static tictactoe.Symbol.O;
import static tictactoe.Symbol.VACANT;
import static tictactoe.Symbol.X;
import static tictactoe.grid.Grid.*;
import static tictactoe.grid.RowBuilder.aRowBuilder;

/**
 * Created by Georgina on 17/05/2015.
 */
@RunWith(Parameterized.class)
public class GridHasFreeCellAtIndexTest {

    private static final Row EMPTY_TOP_ROW = aRowBuilder().withHorizontalRow(VACANT, VACANT, VACANT, 0).build();
    private static final Row EMPTY_MIDDLE_ROW = aRowBuilder().withHorizontalRow(VACANT, VACANT, VACANT, NUMBER_OF_CELLS_IN_ROW).build();
    private static final Row EMPTY_BOTTOM_ROW = aRowBuilder().withHorizontalRow(VACANT, VACANT, VACANT, BOTTOM_ROW_OFFSET).build();
    private static final int NO_OFFSET = 0;

    private final Row topRow;
    private final Row bottomRow;
    private final Row middleRow;
    private final int freeCellIndex;

    public GridHasFreeCellAtIndexTest(Row top, Row middle, Row bottom, int index) {
        this.topRow = top;
        this.middleRow = middle;
        this.bottomRow = bottom;
        this.freeCellIndex = index;
    }

    @Parameterized.Parameters
    public static Collection dataSetup() {
        return Arrays.asList(new Object[][]{
                {
                        EMPTY_TOP_ROW,
                        EMPTY_MIDDLE_ROW,
                        EMPTY_BOTTOM_ROW,
                        0
                },
                {
                        aRowBuilder().withHorizontalRow(VACANT, X, O, NO_OFFSET).build(),
                        EMPTY_MIDDLE_ROW,
                        EMPTY_BOTTOM_ROW,
                        0
                },

                {
                        EMPTY_TOP_ROW,
                        aRowBuilder().withHorizontalRow(O, O, VACANT, NUMBER_OF_CELLS_IN_ROW).build(),
                        EMPTY_BOTTOM_ROW,
                        5
                },

                {
                        EMPTY_TOP_ROW,
                        EMPTY_MIDDLE_ROW,
                        aRowBuilder().withHorizontalRow(X, VACANT, X, BOTTOM_ROW_OFFSET).build(),
                        7
                }

        });
    }

    @Test
    public void indicatesAGridHasFreeCellAtGivenIndex() {
        Grid gridWithFreeCell = new Grid(topRow, middleRow, bottomRow);
        assertThat(gridWithFreeCell.isEmptyAt(freeCellIndex), is(true));
    }
}

GridHasNoFreeCellAtIndexTest
----------------------------

package tictactoe.grid;

import org.junit.Test;
import org.junit.runner.RunWith;
import org.junit.runners.Parameterized;

import java.util.Arrays;
import java.util.Collection;

import static org.hamcrest.MatcherAssert.assertThat;
import static org.hamcrest.Matchers.is;
import static tictactoe.Symbol.O;
import static tictactoe.Symbol.VACANT;
import static tictactoe.Symbol.X;
import static tictactoe.grid.Grid.BOTTOM_ROW_OFFSET;
import static tictactoe.grid.Grid.NUMBER_OF_CELLS_IN_ROW;
import static tictactoe.grid.RowBuilder.aRowBuilder;

/**
 * Created by Georgina on 17/05/2015.
 */
@RunWith(Parameterized.class)
public class GridHasNoFreeCellAtIndexTest {

    private static final Row EMPTY_TOP_ROW = aRowBuilder().withHorizontalRow(VACANT, VACANT, VACANT, 0).build();
    private static final Row EMPTY_MIDDLE_ROW = aRowBuilder().withHorizontalRow(VACANT, VACANT, VACANT, NUMBER_OF_CELLS_IN_ROW).build();
    private static final Row EMPTY_BOTTOM_ROW = aRowBuilder().withHorizontalRow(VACANT, VACANT, VACANT, BOTTOM_ROW_OFFSET).build();
    private static final int NO_OFFSET = 0;

    private final Row topRow;
    private final Row bottomRow;
    private final Row middleRow;
    private final int occupiedCellIndex;

    public GridHasNoFreeCellAtIndexTest(Row top, Row middle, Row bottom, int index) {
        this.topRow = top;
        this.middleRow = middle;
        this.bottomRow = bottom;
        this.occupiedCellIndex = index;
    }

    @Parameterized.Parameters
    public static Collection dataSetup() {
        return Arrays.asList(new Object[][]{
                {
                        aRowBuilder().withHorizontalRow(X, O, X, NO_OFFSET).build(),
                        EMPTY_MIDDLE_ROW,
                        EMPTY_BOTTOM_ROW,
                        2
                },
                {
                        EMPTY_TOP_ROW,
                        aRowBuilder().withHorizontalRow(X, O, X, NUMBER_OF_CELLS_IN_ROW).build(),
                        EMPTY_BOTTOM_ROW,
                        4
                },
                {
                        EMPTY_TOP_ROW,
                        EMPTY_MIDDLE_ROW,
                        aRowBuilder().withHorizontalRow(X, O, X, BOTTOM_ROW_OFFSET).build(),
                        8
                }

        });
    }

    @Test
    public void indicatesAGridHasNoFreeCellAtSpecifiedIndex() {
        Grid gridWithOccupiedCell = new Grid(topRow, middleRow, bottomRow);
        assertThat(gridWithOccupiedCell.isEmptyAt(occupiedCellIndex), is(false));
    }
}


Row
----
package tictactoe.grid;

import tictactoe.Symbol;

import static tictactoe.Symbol.VACANT;
import static tictactoe.grid.Grid.NUMBER_OF_CELLS_IN_ROW;

/**
 * Created by Georgina on 17/05/2015.
 */
class Row {
    private static final int FIRST_CELL_INDEX = 0;
    private Cell[] cells = new Cell[NUMBER_OF_CELLS_IN_ROW];

    Row(Cell[] cells) {
        this.cells = cells.clone();
    }

    public Symbol getSymbolAt(int index) {
        return cells[index].getSymbol();
    }

    public boolean isWinningRow() {
        Symbol firstSymbol = getSymbolOfFirstCell(FIRST_CELL_INDEX);
        for (Cell cell : cells) {
            if (!symbolsAllMatch(firstSymbol, cell.getSymbol())) {
                return false;
            }
        }
        return true;
    }

    private boolean symbolsAllMatch(Symbol firstSymbol, Symbol symbol) {
        if (isVacant(firstSymbol) || !symbolsMatch(symbol, firstSymbol)) {
            return false;
        }
        return true;
    }

    private boolean symbolsMatch(Symbol symbolToMatch, Symbol currentSymbol) {
        return symbolToMatch.equals(currentSymbol);
    }

    private boolean isVacant(Symbol playersSymbol) {
        return playersSymbol == VACANT;
    }

    public Symbol getSymbolOfFirstCell(int index) {
        return cells[index].getSymbol();
    }

    public Cell[] getCells() {
        return cells;
    }
}

RowBuilder
----------
package tictactoe.grid;

import tictactoe.Symbol;

/**
 * Created by Georgina on 17/05/2015.
 */
public final class RowBuilder {
    private Cell[] cells;

    private RowBuilder() {

    }

    public static RowBuilder aRowBuilder() {
        return new RowBuilder();
    }

    public RowBuilder withHorizontalRow(Symbol zero, Symbol one, Symbol two, int offset) {
        this.cells = new Cell[]{
                new Cell(zero, offset),
                new Cell(one, ++offset),
                new Cell(two, ++offset)
        };
        return this;
    }

    public Row build() {
        return new Row(cells);
    }
}

RowGenerator = in prod source
------------
package tictactoe.grid;

import tictactoe.Symbol;

import static tictactoe.grid.Grid.NUMBER_OF_CELLS_IN_ROW;
import static tictactoe.grid.Grid.TOTAL_CELLS;

public class RowGenerator {

    private Cell[] cells;

    private RowGenerator() {

    }

    public static RowGenerator aRowGenerator() {
        return new RowGenerator();
    }

    public RowGenerator withVerticalRow(Symbol top, Symbol middle, Symbol bottom, int startingOffset) {
        this.cells = new Cell[]{
                new Cell(top, startingOffset),
                new Cell(middle, NUMBER_OF_CELLS_IN_ROW + startingOffset),
                new Cell(bottom, 2 * NUMBER_OF_CELLS_IN_ROW + startingOffset)
        };
        return this;
    }



    public RowGenerator withLeftDiagonal(Symbol top, Symbol middle, Symbol bottom) {
        this.cells = new Cell[]{
                new Cell(top, 0),
                new Cell(middle, NUMBER_OF_CELLS_IN_ROW + 1),
                new Cell(bottom, TOTAL_CELLS - 1)
        };
        return this;
    }


    public RowGenerator withRightDiagonal(Symbol top, Symbol middle, Symbol bottom) {
        this.cells = new Cell[]{
                new Cell(top, NUMBER_OF_CELLS_IN_ROW - 1),
                new Cell(middle, NUMBER_OF_CELLS_IN_ROW + 1),
                new Cell(bottom, 2 * NUMBER_OF_CELLS_IN_ROW)
        };
        return this;
    }

    public Row generate() {
        return new Row(cells);
    }

}
