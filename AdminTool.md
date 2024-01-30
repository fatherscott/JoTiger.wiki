프레임 워크의 선택
=============

C#을 쓴다면 Blazor
-------------
* Blazor가 최고의 선택이 아닐까 싶지만.
* MessageBox가 좀 괴롭다.
  * 하지만 안되는 건 아니니
* https://dotnet.microsoft.com/en-us/apps/aspnet/web-apps/blazor


Radzen Blazor Components
-------------
* Blazor라면 이 Components가 으뜸일 거 같다
* https://blazor.radzen.com/

```html
<tbody>
	<tr>
		<td>
			<input type="text" class="form-control" @bind="Ticket" readonly />
		</td>
		<td>
			<input type="text" class="form-control" @bind="Pos" readonly />
		</td>
		<td>
			<input type="text" class="form-control" @bind="Limit" readonly />
		</td>
		<td>
			<input type="text" class="form-control" @bind="Waiting" readonly />
		</td>
		<td>
			<input type="text" class="form-control" @bind="RPM" readonly />
		</td>
	</tr>
	<tr>
		<td colspan="5" align="right">
			<LoadingButton class="btn btn-danger float-right mr-1" Type="ButtonTypes.Submit" OnClicked="@(e=>Reset())">
				<Content>
					<i class="fa fa-exclamation mr-1"></i>Reset
				</Content>
				<LoadingContent>
					<i class="fa fa-spinner fa-spin"></i> Processing...
				</LoadingContent>
			</LoadingButton>
		</td>
	</tr>
</tbody>
</table>
```