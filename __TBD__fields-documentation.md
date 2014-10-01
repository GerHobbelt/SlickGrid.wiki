cellMetaInfo.outputPlainText
columnDef.asyncPostRender
columnDef.children
columnDef.children.length
columnDef.columnId
columnDef.cssClass
columnDef.dataItemColumnValueExtractor
columnDef.dataItemColumnValueSetter
columnDef.defaultSortAsc
columnDef.editor
columnDef.editorOptions
columnDef.field
columnDef.focusable
columnDef.footerCssClass
columnDef.footerRowToolTip
columnDef.formatter
columnDef.formatterOptions
columnDef.headerCssClass
columnDef.headerFormatter
columnDef.headerRowFormatter
columnDef.headerRowToolTip
columnDef.id
columnDef.initialFooterRowValue
columnDef.initialHeaderRowValue
columnDef.maxWidth
columnDef.minWidth
columnDef.name
columnDef.selectable
columnDef.sortable
columnDef.sortAsc
columnDef.spacers
columnDef.spacers.length
columnDef.toolTip
columnDef.values
columnDef.width
columnMetadata.colspan
columnMetadata.cssClass
columnMetadata.dataItemColumnValueExtractor
columnMetadata.dataItemColumnValueSetter
columnMetadata.editor
columnMetadata.focusable
columnMetadata.formatter
columnMetadata.headerRowFormatter
columnMetadata.rowspan
columnMetadata.selectable
columnMetadata.transparent
columnOverrides
columnOverrides.headerFormatter
config.css
config.format
config.height
config.node
config.outputPlainText
config.uid
config.value
currentEditor.focus
currentEditor.hide
currentEditor.isValueChanged
currentEditor.loadValue
currentEditor.position
currentEditor.serializeValue
currentEditor.show
currentEditor.validate
data.getHeaderItemMetadata
data.getHeaderRowItemMetadata
data.getItem
data.getItemMetadata
data.getLength
data.length
flash_options.cssClass
flash_options.delay
flash_options.speed
flash_options.times
options.addNewRowCssClass
options.asyncEditorLoadDelay
options.asyncEditorLoading
options.asyncPostRenderDelay
options.asyncPostRenderSlice
options.asyncRenderDelay
options.autoEdit
options.autoHeight
options.cellFlashingCssClass
options.clearCellBeforeEdit
options.clone
options.createCssRulesCallback
options.dataItemColumnValueExtractor
options.dataItemColumnValueSetter
options.defaultColumnWidth
options.defaultEditor
options.defaultFormatter
options.defaultHeaderFormatter
options.defaultHeaderRowFormatter
options.editable
options.editCommandHandler
options.editorFactory
options.editorFactory.getEditor
options.editorLock
options.editorOptions
options.enableAddRow
options.enableAsyncPostRender
options.enableCellNavigation
options.enableColumnReorder
options.enableTextSelectionOnCells
options.explicitInitialization
options.footerRowHeight
options.forceFitColumns
options.forceSyncScrolling
options.formatterFactory
options.formatterFactory.getFormatter
options.formatterFactory.getHeaderFormatter
options.formatterFactory.getHeaderRowFormatter
options.formatterOptions
options.fullWidthRows
options.headerRowHeight
options.leaveSpaceForNewRows
options.maxHeight
options.minHeight
options.multiColumnSort
options.resizable
options.rowHeight
options.selectedCellCssClass
options.showFooterRow
options.showHeaderRow
options.showTopPanel
options.syncColumnCellResize
options.topPanelHeight
rowMetadata.columns
rowMetadata.dataItemColumnValueExtractor
rowMetadata.dataItemColumnValueSetter
rowMetadata.editor
rowMetadata.focusable
rowMetadata.formatter
rowMetadata.headerFormatter
rowMetadata.headerRowFormatter
rowMetadata.height
rowMetadata.selectable
self.onActiveCellChanged
self.onActiveCellChanging
self.onActiveCellPositionChanged
self.onAddNewRow
self.onBeforeCellEditorDestroy
self.onBeforeDestroy
self.onBeforeEditCell
self.onBeforeFooterRowCellDestroy
self.onBeforeHeaderCellDestroy
self.onBeforeHeaderRowCellDestroy
self.onCanvasWidthChanged
self.onCellChange
self.onCellCssStylesChanged
self.onClick
self.onColumnsReordered
self.onColumnsReordering
self.onColumnsResized
self.onColumnsResizing
self.onColumnsStartReorder
self.onColumnsStartResize
self.onContextMenu
self.onDblClick
self.onDrag
self.onDragEnd
self.onDragInit
self.onDragStart
self.onFocusIn
self.onFocusMoved
self.onFocusOut
self.onFocusSet
self.onFooterRowCellRendered
self.onHeaderCellRendered
self.onHeaderClick
self.onHeaderContextMenu
self.onHeaderContextMenu.handlers
self.onHeaderDblClick
self.onHeaderDrag
self.onHeaderDragEnd
self.onHeaderDragInit
self.onHeaderDragStart
self.onHeaderMouseEnter
self.onHeaderMouseLeave
self.onHeaderRowCellRendered
self.onKeyDown
self.onMouseEnter
self.onMouseLeave
self.onRowsRendered
self.onScroll
self.onSelectedRowsChanged
self.onSort
self.onValidationError
self.onViewportChanged
this.appliedValue
this.debug
this.editor.applyValue
this.eval
this.notify
this.prevSerializedValue
this.row
this.serializedValue





function mkCellHtml(row, cell, rowMetadata, columnMetadata, rowDataItem) {
      var info = $.extend({}, options.formatterOptions, m.formatterOptions, {
        cellCss: cellCss,
        cellStyles: cellStyles,
        html: "",
        colspan: colspan,
        rowspan: rowspan,
        cellHeight: cellHeight,
        rowMetadata: rowMetadata,
        columnMetadata: columnMetadata
      });
      if (rowDataItem) {
        var value = getDataItemValueForColumn(rowDataItem, m, rowMetadata, columnMetadata);
        // allow the formatter to edit the outer cell's DIV CSS as well:
        info.html = getFormatter(row, cell)(row, cell, value, m, rowDataItem, info);
      }
      return info;







function getCellValueAndInfo(row, cell, config) {
      var info = {
          cellCss: cellCss,
          cellStyles: [],
          html: "",
          row: row,
          cell: cell,
          colspan: colspan,
          rowspan: rowspan,
          cellHeight: cellHeight,
          isNonStandardCellHeight: false,
          column: m,
          rowDataItem: rowDataItem,
          rowMetadata: rowMetadata,
          columnMetadata: columnMetadata,
          formatterOptions: $.extend({}, options.formatterOptions, m.formatterOptions),
          editorOptions: $.extend({}, options.editorOptions, m.editorOptions),
          outputPlainText: config.outputPlainText || false
      };

      if (config.height) {
        var altCellHeight = getCellHeight(row, rowspan);
        info.isNonStandardCellHeight = (cellHeight != altCellHeight);
        info.cellHeight = cellHeight;
      }

      if (config.uid) {
        info.uid = mkSaneId(m, cell);
      }
      if (config.node) {
        info.cellNode = getCellNode(row, cell, true);
      }

      if (rowDataItem && config.value) {
        var value = getDataItemValueForColumn(rowDataItem, m, rowMetadata, columnMetadata);
        info.value = value;
        info.formatter = getFormatter(row, cell);
        if (config.format) {
          info.html = info.formatter(row, cell, value, m, rowDataItem, info);
        }
      }
      return info;








